# Security Implementation Guide
**ImpressCMS News Module - Security Fixes**  
**Date:** 2025-12-21  
**Version:** 1.19+security-fixes

---

## Overview

This document provides guidance on implementing the security fixes applied to the ImpressCMS News module. All **critical SQL injection vulnerabilities** and **deprecated function usage** have been addressed.

---

## Changes Implemented

### 1. SQL Injection Fixes

#### 1.1 Fixed Files
- `/article.php` - Lines 237-277
- `/rss.php` - Lines 78-96
- `/blocks/news_article_recent.php` - Lines 39-67
- `/tags_directory.php` - Lines 36-49
- `/archive.php` - Lines 60-63

#### 1.2 What Was Changed

**Before (Vulnerable):**
```php
$query = "SELECT * FROM " . $table . " WHERE `id` = '" . $clean_id . "'";
$result = icms::$xoopsDB->query($query);
```

**After (Secure):**
```php
$query = sprintf(
    "SELECT * FROM %s WHERE `id` = %d",
    $table,
    (int)$clean_id
);
$result = icms::$xoopsDB->query($query);
```

**Key Improvements:**
1. ✅ Use `sprintf()` for query construction
2. ✅ Explicit `(int)` casting for all integer values
3. ✅ No string concatenation with user input
4. ✅ Proper error handling with user-friendly messages

---

### 2. Deprecated Function Removal

#### 2.1 mysql_real_escape_string() Replacement

**File:** `/include/functions.php`

**Before:**
```php
$clean_text = mysql_real_escape_string($dirty_text);
```

**After:**
```php
$clean_text = icms::$xoopsDB->escape($dirty_text);
```

**Impact:**
- ✅ PHP 7.0+ compatible
- ✅ PHP 8.x compatible
- ✅ Uses ImpressCMS database abstraction

#### 2.2 get_magic_quotes_gpc() Removal

**File:** `/oaipmh_target.php`

**Before:**
```php
if(get_magic_quotes_gpc()) {
    $dirty_vars = unserialize(stripslashes(urldecode($token)));
} else {
    $dirty_vars = unserialize(urldecode($token));
}
```

**After:**
```php
// magic_quotes_gpc removed in PHP 5.4+
$dirty_vars = unserialize(urldecode($token));
```

---

### 3. Input Validation Improvements

#### 3.1 Admin Operation Validation

**File:** `/admin/article.php`

**Before:**
```php
if (isset($_GET['op'])) $clean_op = htmlentities($_GET['op']);
```

**After:**
```php
$clean_op = '';
if (isset($_GET['op']) && in_array($_GET['op'], $valid_op, TRUE)) {
    $clean_op = $_GET['op'];
}
```

**Why This Matters:**
- `htmlentities()` is NOT appropriate for validating operation names
- Whitelist validation ensures only expected operations are accepted
- Prevents operation manipulation attacks

---

### 4. Error Handling Improvements

#### 4.1 New Language Constants

**Files:** 
- `/language/english/common.php`
- `/language/german/common.php`

**Added Constants:**
```php
define("_CO_NEWS_DATABASE_ERROR", "A database error occurred. Please try again later.");
define("_CO_NEWS_INVALID_TOKEN", "Invalid security token. Please try again.");
```

#### 4.2 Error Display

**Before:**
```php
if (!$result) {
    echo 'Error';
    exit;
}
```

**After:**
```php
if (!$result) {
    icms_core_Message::error(_CO_NEWS_DATABASE_ERROR);
    redirect_header('index.php', 3, _CO_NEWS_DATABASE_ERROR);
    exit;
}
```

---

## Testing Recommendations

### 1. Functional Testing

Test all major module functions to ensure security fixes don't break functionality:

#### Test Checklist:
- [ ] View article list (index)
- [ ] View single article
- [ ] Filter articles by tag
- [ ] View RSS feed
- [ ] View RSS feed filtered by tag
- [ ] View archive page
- [ ] View tags directory
- [ ] Display recent articles block
- [ ] Admin: Create new article
- [ ] Admin: Edit existing article
- [ ] Admin: Delete article

### 2. Security Testing

#### SQL Injection Tests:

**Test 1: Tag ID Parameter**
```
# Should fail gracefully, not execute SQL
article.php?tag_id=1' OR '1'='1
article.php?tag_id=1 UNION SELECT * FROM users--
```

**Expected Result:** No SQL error, parameter treated as integer 1 or 0

**Test 2: Article ID Parameter**
```
# Should fail gracefully
article.php?article_id=999' OR '1'='1
```

**Expected Result:** Article not found or redirected, no SQL error

#### XSS Tests:

**Test 1: Article Title**
```
Create article with title: <script>alert('XSS')</script>
```

**Expected Result:** Script tags should be escaped or stripped

**Test 2: Creator Field**
```
Set creator to: <img src=x onerror=alert(1)>
```

**Expected Result:** HTML tags should be escaped

### 3. PHP Compatibility Testing

Test on multiple PHP versions:
- [ ] PHP 7.4
- [ ] PHP 8.0
- [ ] PHP 8.1
- [ ] PHP 8.2

**Expected Result:** No deprecated function warnings or errors

---

## Upgrade Instructions

### For Existing Installations

1. **Backup Your Site**
   ```bash
   # Backup database
   mysqldump -u username -p database_name > backup_$(date +%Y%m%d).sql
   
   # Backup files
   tar -czf news_module_backup_$(date +%Y%m%d).tar.gz /path/to/modules/news/
   ```

2. **Update Module Files**
   - Replace all files in `/modules/news/` with the secured versions
   - Ensure file permissions remain correct (644 for files, 755 for directories)

3. **Clear Cache**
   ```php
   # In ImpressCMS admin panel:
   System > Maintenance > Clear Cache
   ```

4. **Test Thoroughly**
   - Follow the functional testing checklist above
   - Monitor error logs for any issues

### For New Installations

Simply install the module as normal. All security fixes are included.

---

## Additional Security Recommendations

### 1. CSRF Protection (To Be Implemented)

**Priority:** HIGH  
**Status:** Recommended for future release

For state-changing operations (create, update, delete), add CSRF token validation:

```php
// In admin forms
<?php
icms_core_SecurityToken::setTokenInput();
?>

// In admin handlers
if (!icms_core_SecurityToken::validate()) {
    redirect_header('article.php', 3, _CO_NEWS_INVALID_TOKEN);
    exit();
}
```

**Files that would benefit:**
- `/admin/article.php` - All CUD operations
- `/comment_post.php`
- `/comment_edit.php`
- `/comment_delete.php`

### 2. Template Security Review

**Current Status:** ImpressCMS IPF handles escaping via `getVar('field', 'e')`

**Recommendation:** Verify all user-controlled data is retrieved with 'e' format:
```php
// In Article.php
$article['title'] = $this->getVar('title', 'e');  // ✅ Escaped
$article['creator'] = $this->getVar('creator', 'e');  // ✅ Escaped
$article['description'] = $this->getVar('description');  // ⚠️ Review if HTML
```

**For HTML Content:**
- `description` and `extended_text` fields contain rich HTML
- Should be sanitized server-side with HTML Purifier or similar
- Consider adding configuration option for allowed HTML tags

### 3. File Upload Security

**Current Status:** No custom file upload handlers detected. Uses ImpressCMS IPF image upload.

**If adding file uploads:**
```php
// Whitelist allowed extensions
$allowed_extensions = array('jpg', 'jpeg', 'png', 'gif');

// Validate MIME type server-side
$finfo = finfo_open(FILEINFO_MIME_TYPE);
$mime = finfo_file($finfo, $_FILES['upload']['tmp_name']);
finfo_close($finfo);

$allowed_mimes = array('image/jpeg', 'image/png', 'image/gif');
if (!in_array($mime, $allowed_mimes)) {
    // Reject upload
}

// Generate random filename
$filename = bin2hex(random_bytes(16)) . '.' . $extension;
```

### 4. Session Security

**Recommendation:** Ensure ImpressCMS core handles:
- Session regeneration on login
- Session destruction on logout
- Secure and HttpOnly flags on session cookies

**Verify in ImpressCMS configuration:**
```php
// In mainfile.php or ImpressCMS config
ini_set('session.cookie_httponly', 1);
ini_set('session.cookie_secure', 1);  // If using HTTPS
ini_set('session.use_strict_mode', 1);
```

### 5. Database Security

**Best Practice:** Use ImpressCMS Criteria API instead of raw SQL

**Example:**
```php
// Instead of raw SQL query
$query = sprintf("SELECT * FROM %s WHERE status = %d", $table, 1);
$result = icms::$xoopsDB->query($query);

// Use Criteria API
$criteria = new icms_db_criteria_Compo();
$criteria->add(new icms_db_criteria_Item('status', 1));
$criteria->setSort('date');
$criteria->setOrder('DESC');
$objects = $handler->getObjects($criteria);
```

**Benefits:**
- Type-safe by design
- Automatic escaping
- Cleaner code
- Less SQL injection risk

### 6. Content Security Policy (CSP)

**Recommendation:** Add CSP headers to prevent XSS attacks

**In `.htaccess` or server configuration:**
```apache
# Add Content Security Policy
Header set Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval' https://connect.facebook.net; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' data:; connect-src 'self'; frame-src https://www.facebook.com;"
```

**Note:** Adjust based on your actual requirements, especially for Facebook comments integration.

### 7. Logging and Monitoring

**Recommendation:** Log security-relevant events

```php
// Log failed authentication attempts
icms::$logger->log(XOBJ_LOG_WARNING, 'Failed login attempt from IP: ' . $_SERVER['REMOTE_ADDR']);

// Log suspicious activity
if ($failed_attempts > 5) {
    icms::$logger->log(XOBJ_LOG_ERROR, 'Multiple failed attempts from IP: ' . $_SERVER['REMOTE_ADDR']);
}
```

**Monitor:**
- Failed login attempts
- SQL errors (may indicate injection attempts)
- Unusual access patterns
- Large file uploads
- Rapid-fire requests (potential DoS)

---

## Security Checklist for Deployment

### Pre-Deployment
- [ ] All SQL queries use sprintf() with proper type casting
- [ ] No deprecated PHP functions remain
- [ ] Input validation uses whitelist approach
- [ ] Error messages are user-friendly (no debug info)
- [ ] Language constants are defined
- [ ] Code passes static analysis (PHPStan, Psalm)

### Deployment
- [ ] Files uploaded with correct permissions (644/755)
- [ ] Database credentials are secure
- [ ] ImpressCMS is up to date
- [ ] PHP version is 7.4 or higher
- [ ] All caches cleared
- [ ] Error logging enabled (but display_errors = Off)

### Post-Deployment
- [ ] Functional tests passed
- [ ] Security tests passed
- [ ] No errors in logs
- [ ] Module appears in ImpressCMS admin
- [ ] Articles can be created/edited/deleted
- [ ] RSS feeds work correctly
- [ ] Blocks display correctly

---

## Troubleshooting

### Issue: "Call to undefined function mysql_real_escape_string()"

**Cause:** Running on PHP 7.0+ where mysql_* functions are removed

**Solution:** All instances have been replaced. Update to latest version.

### Issue: Database query errors

**Cause:** Possible issue with sprintf() format strings

**Solution:** Check error log for specific query. Verify all `%d` placeholders have `(int)` casts.

### Issue: "Fatal error: Uncaught Error: Call to undefined function get_magic_quotes_gpc()"

**Cause:** Running on PHP 7.4+ where function is removed

**Solution:** Updated. Magic quotes check has been removed from oaipmh_target.php.

### Issue: Articles not displaying

**Cause:** Possible issue with query changes

**Solution:** 
1. Check error log for database errors
2. Verify database table structure is correct
3. Clear ImpressCMS cache
4. Check article online_status and date fields

---

## Performance Considerations

The security fixes should have minimal performance impact:

1. **sprintf() vs concatenation:** Negligible difference
2. **Type casting:** Minimal overhead
3. **Error handling:** Only triggered on errors

**If experiencing performance issues:**
- Enable query caching in ImpressCMS
- Use opcode caching (OPcache)
- Consider switching to ImpressCMS Criteria API for complex queries

---

## Support and Reporting

### Reporting Security Issues

If you discover a security vulnerability:

1. **DO NOT** post publicly
2. Email the maintainer: simon@isengard.biz or david@impresscms.org
3. Include:
   - Detailed description
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

### Getting Help

- ImpressCMS Forums: https://www.impresscms.org/modules/iforum/
- Module Repository: https://github.com/fiammybe/news
- ImpressCMS Wiki: https://www.impresscms.org/modules/simplywiki/

---

## Version History

### v1.19+security-fixes (2025-12-21)
- Fixed 5 SQL injection vulnerabilities
- Removed deprecated mysql_real_escape_string()
- Removed deprecated get_magic_quotes_gpc()
- Improved input validation
- Enhanced error handling
- Added language constants

### v1.19 (Previous)
- Base version before security audit

---

## Credits

**Security Audit:** GitHub Copilot Security Agent  
**Original Module:** Madfish (Simon Wilkinson)  
**Maintainer:** fiammybe (David Janssens)  

---

## License

GNU General Public License (GPL) v2.0 or later  
https://www.gnu.org/licenses/old-licenses/gpl-2.0.html

---

**Last Updated:** 2025-12-21  
**Document Version:** 1.0
