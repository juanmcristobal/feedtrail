# History


## 0.3.3 (2026-12-13)


* Fixed parsing feeds containing invalid XML control characters.


## 0.3.2 (2026-10-27)


* Fixed quadratic regex backtracking (ReDoS) in image and RSS author extraction that let a malicious feed stall parsing.


## 0.3.1 (2026-06-30)


* Added a `feedtrail` command-line entry point for parsing XML from standard input.
* Added support for parsing byte-string XML content.
* Documented command-line usage with a generic feed URL and linked `crawlsmith`.


## 0.1.0 (2026-03-25)


* First release.
