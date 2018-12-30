## # winconsole 

no unicode, specific comment NOT to use fprintf, outputs to std_err:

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



