### 0.20.1





* dropped the direct MulleFoundation dependency; the base Foundation classes
  used by the NSDate formatter/parser caches (NSDateFormatter, NSLocale,
  NSTimeZone) are now obtained transitively through MulleObjCInetFoundation
* raised the minimum required MulleObjCInetFoundation version to 0.21
  (accepted range now below 0.22), replacing the former MulleFoundation
  version window check in the generated versioncheck header
* public API is unchanged



* MulleObjCHTTPFoundation no longer imports or links against MulleFoundation
* smaller dependency footprint for users building the library



* reorganize agent guidance into a situation-to-command reference
* document build, dependency, test, and staleness workflows
* consolidate C and mulle-objc style, memory, and API conventions

## 0.20.0










feature: add date parsing and fix HTML entity unescaping

* NSDate gains `+mulleDateWithHTTPDateString:`, `+mulleDateWithISO8601String:` and `+mulleDateWithString:` for RFC 1123, RFC 822, RFC 3339 and ISO 8601 feed dates
* the combined `+mulleDateWithString:` tries both dialects, as syndication feeds use them interchangeably
* HTML numeric entities above the BMP (e.g. `&#x1F600;`) now decode to a single UTF-32 code point instead of a rejected surrogate pair
* surrogate and out-of-range code points are left untouched rather than producing invalid characters


### 0.19.2

Various small improvements

### 0.19.1

Various small improvements
