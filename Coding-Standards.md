# Summary
The coding conventions used by the current project are virtually the same as the official conventions recommended by Microsoft, for both Visual Basic .NET and C# code. The only differences of note are the conventions that the current project uses to name private fields and constants.

Also, make sure to read the "Horizontal Tabs vs Spaces" section.

# Current Coding Conventions
**Namespaces:** PascalCase

**Types:** PascalCase

**Methods:** PascalCase

**Properties:** PascalCase

**Private fields:** _PascalCasePrefixedWithUnderscore

**Enum values:** PascalCase

**Parameters:** camelCase

**Constants:** UPPER_CASE

**Indentation:** 4 spaces (not horizontal tabs; see the "Horizontal Tabs vs Spaces" section)

# Microsoft's Visual Basic .NET Coding Conventions
**Namespaces:** PascalCase

**Types:** PascalCase

**Interfaces:** PascalCase

**Methods:** PascalCase

**Properties:** PascalCase

**Events:** PascalCase

**Private fields:** Undefined

**Enum values:** PascalCase

**Parameters:** camelCase

**Indentation:** 4 spaces (not horizontal tabs; see the "Horizontal Tabs vs Spaces" section)

For more detailed information, see the sources below.

## Sources
* [Microsoft Visual Basic .NET Coding Conventions](https://msdn.microsoft.com/en-us/library/h63fsef3.aspx)
* [Microsoft's .NET Framework Naming Guidelines](https://msdn.microsoft.com/en-us/library/ms229002.aspx)
* [Microsoft .NET Framework Capitalization Conventions](https://msdn.microsoft.com/en-us/library/ms229043.aspx)


# Microsoft's C# Coding Conventions
**Namespaces:** PascalCase

**Types:** PascalCase

**Interfaces:** PascalCase

**Methods:** PascalCase

**Properties:** PascalCase

**Events:** PascalCase

**Private fields:** Undefined

**Enum values:** PascalCase

**Parameters:** camelCase

**Indentation:** 4 spaces (not tabulators; see the "Horizontal Tabs vs Spaces" section)

For more detailed information, see the sources below.

## Sources
* [Microsoft's C# Coding Conventions](https://msdn.microsoft.com/en-us/library/ff926074.aspx)
* [Microsoft's .NET Framework Naming Guidelines](https://msdn.microsoft.com/en-us/library/ms229002.aspx)
* [Microsoft .NET Framework Capitalization Conventions](https://msdn.microsoft.com/en-us/library/ms229043.aspx)

# Teams Standard Decision
This will be decided during our meeting on 2016-08-31 (Wednesday).

# Horizontal Tabs vs Spaces
Advanced text editors (like Notepad++, Sublime Text, gedit, pluma and Kate) allow you to configure the Tab key to behave in either of 2 ways:

1. Insert a horizontal tab. This is a single character with a variable size.
2. Insert a variable number of spaces, in such a way as to imitate the way that horizontal tabs work.

The maximum length of horizontal tabs (e.g. 2, 4, 8, etc.) is determined by the text editor that is reading the file. As such, different users may see a different indentation on the same file, depending on how their text editor is configured.

On the other hand, the maximum number of indentation spaces (e.g. 2, 4, 8, etc.) is determined by the text editor that is inserting the spaces. Once they are inserted, the number of spaces will not change when someone else views the file, so everyone will see the same indentation.

The following screenshot illustrates these configuration options (in this case, the text editor is Kate):
![Kate's Indentation options](https://raw.githubusercontent.com/wiki/weicong-me/Battleship/images/horizontal_tabs_vs_spaces/Kate.png)