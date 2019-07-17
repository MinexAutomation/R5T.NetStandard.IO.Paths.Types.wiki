The fundamental path operation is combining two path segments into a single path segment using a directory separator. Creating a file-path from a directory-path and file-name is an example.

This operation is, at base, just a string concatenation, but with one caveat: what directory separator should go between the end of the directory path and the beginning of the file name?

There are only two choices: the Windows directory separator '\' and the non-Windows directory separator '/'.

# Specified Directory Separator

In the simplest case, the directory separator to be used is specified. Then the combination operation is really just concatenating the specified directory path, directory separator, and file name.

But even in this case, at the string-level of abstraction, there can be difficulties. What if the directory path is properly directory indicated (ends with a directory separator)? In this case, a simple concatenation would yield an invalid path, one with two sequential directory separators. Thus, unless the simple operation is requested, the directory path must be checked for whether it is directory indicated before concatenation.

# Unspecified Directory Separator

But what if the directory separator is not specified? In this case there are several ways the string-level abstraction can get a directory separator:

## Detect Directory Separator

Given a path, especially a directory path, there is a usually a directory separator in the path. Finding the directory separator used by the path, or in the case of mixed paths that have both Windows and non-Windows directory separators, the dominating directory separator (the first directory separator in the path), allows detecting which directory separator should be used by a path.

But what if a path has no directory separators? This can actually happen. For example, the relative path from a directory to a child file or directory is just the file or directory name, and usually the directory name is not directory indicated. In this case a Default/Strict/base pattern is followed. If you use the function IsWindowsPathDefault(), if no directory separator can be detected, a Windows directory separator will be assumed and the function will return true. If you instead use the IsWindowsPathStrict(), if no directory separator can be detected, then no directory separator will be assumed and the function will return false.
