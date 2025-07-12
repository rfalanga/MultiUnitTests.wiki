# Welcome to the MultiUnitTests wiki!

At work a contractor suggested that he wanted to use multiple unit testing frameworks in the same .NET project. I've never heard of such a thing being done before. I can't imagine why someone would want to add xUnit, nUnit, and MSTest into an application. And have it work with in a GitHub Action/Workflow. So, this application is I am going to test the idea. This is an ASP.NET MVC project that was generated from the Visual Studio template, and that's all I'm going to do with it. The point is to test xUnit, nUnit, and MSTest all in one application. I've added a DLL project to the MVC project, so I can put in some silly methods that I can try testing with xUnit, nUnit, and MSTest. I just want to know if this is feasible.

## Track in Issues

I've added some issues to track adding and testing xUnit (just finished), MSTest, and nUnit. (Note: I've never written an nUnit unit test before, so this will be new for me.)

## Configuration I used for MSTests

Here are the choices I made, when adding the MSTest Test project to this solution:

- Added .NET 9 (of course)
   - but the Additional Information window, when adding the MSTest project, had "Use MSTest.Sdk" checkbox. It wasn't checked, but I thought I would add it as I thought it likely that developers who typically use MSTest would choose to add it.
- Test runner: VSTest
- Coverage tool: Microsoft.CodeCoverage
   - I am not sure what this is, but it was already selected so I left it alone
- Fixture: None
   - Another thing that I don't know what it is, but this was the default as I left it alone

## Configuration of the nUnit project

First, when I went to add it VS 2022 called it "NUnit 3", so that's what I selected. It is more appropriate for a cross-platform application like .NET 9 can produce. (There was another NUnit project type, but it was for the older .NET Framework.) There was nothing more to configure in VS 2022 other than selecting .NET 9.

Note: I have never used NUnit before, but what I'm doing here is very simple, so it shouldn't be hard.