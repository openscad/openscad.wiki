## # winconsole 

Says `TODO: Fix printing of unicode on console.`

No unicode. There is specific comment NOT to use fprintf. It outputs to std_err:

https://github.com/openscad/openscad/blob/c6a485651fa29f1a878ea454558192492f7467ec/winconsole/winconsole.c#L56

    HANDLE hError = GetStdHandle(STD_ERROR_HANDLE);
    ...
    WriteFile(hError, msg, strlen(msg), NULL, NULL);
winconsole starts openscad.exe with:

    CreateProcessW(NULL, cmd, NULL, NULL, TRUE,CREATE_UNICODE_ENVIRONMENT, NULL, NULL,&info.startupInfo, &info.processInfo)
CREATE_UNICODE_ENVIRONMENT: If this flag is set, the environment block pointed to by lpEnvironment uses Unicode characters. 

**Question**: Does this make opensad.exe std & std_err output Unicode?

## # openscad.exe - Command Line

blah

## # openscad.exe - GUI

Blah blah blacksheep

## Boost

## Qt

## Windows

Windows is UTS-16, re typedefs & functions [READ THIS!](https://docs.microsoft.com/en-us/windows/desktop/learnwin32/working-with-strings) it explains wchar_t, TCHAR, WCHAR, TEXT(), L'...', L"...", function calls ending in W, eg [`GetFullPathNameW`](https://docs.microsoft.com/en-us/windows/desktop/api/fileapi/nf-fileapi-getfullpathnamew)

>On newer file systems, such as NTFS, exFAT, UDFS, and FAT32, Windows stores the long file names on disk in Unicode, which means that the original long file name is always preserved. This is true even if a long file name contains extended characters, regardless of the code page that is active during a disk read or write operation.
(https://docs.microsoft.com/en-au/windows/desktop/FileIO/naming-a-file) 

