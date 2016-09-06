# Regressions and their status
Using the automatic VB.NET to C# code conversion tool (Microsoft's "Convert" add-in for Visual Studio) created the following regressions (a.k.a. new bugs) in the Battleship project:

## RESOLVED
* [UNRESOLVED] List the regressions here
* [RESOLVED] and mark whether you have fixed them ("RESOLVED") or not ("UNRESOLVED")

## UNRESOLVED
### Module to class conversion
VB.NET has a programming construct called a "Module", which mostly equates to a static class in C#. See the following references:
* [Information about the VB.NET "Module" construct](https://msdn.microsoft.com/en-us/library/aaxss7da.aspx)
* [Information about the C# "static class" construct](https://msdn.microsoft.com/en-AU/library/79b3xss3.aspx)
* [Source for my claim that a Module and a static class are mostly equivalent](https://social.msdn.microsoft.com/Forums/en-US/aa2427e3-a57f-4c38-adb9-0496d7e3eb9a/static-class-equivalent-in-vbnet?forum=vblanguage)

As far as I can tell, there is one major difference between a Module and a static class. Members of a VB.NET public Module can be accessed without the use of qualifications (e.g. no need to refer to "GameController.AddNewState"; just "AddNewState" is fine), even without an "Imports" statement. On the other hand, members of a C# public static class must be referred to with the appropriate qualification (e.g. "AddNewState" is not enough; you must refer to "GameController.AddNewState"), unless an appropriate "using" statement is in effect.

In the VB.NET version of our project, most of the files in the root of the "src" folder (but not the files in the "src/Model" folder) contain a Module. The code conversion tool (Microsoft's Convert add-in for Visual Studio) converted each Module to a class (as in a regular class, not a static class).

As such, it will be complicated to get the converted C# code to compile. For each class that was formerly a VB.NET module, we would need to make the class static, make all of its public members static, and either:

1. Change every reference to those members throughout the entire project to refer to the fully qualified name. This would be a lot of work, and is more than I can do in one night.
2. For each file, add a "using" statement for each static class the file makes use of. This would be a quick-and-dirty hack that should get the project to compile for now, but it would violate the Object-Oriented principle of encapsulation. It would create a long-term problem: we would need to ensure that members we add to any class in the project do not have the same name as a member of one of the static classes.