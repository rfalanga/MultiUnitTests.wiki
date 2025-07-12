# Welcome to the MultiUnitTests wiki!

At work a contractor suggested that he wanted to use multiple unit testing frameworks in the same .NET project. I've never heard of such a thing being done before. I can't imagine why someone would want to add xUnit, nUnit, and MSTest into an application. And have it work with in a GitHub Action/Workflow. So, this application is I am going to test the idea. This is an ASP.NET MVC project that was generated from the Visual Studio template, and that's all I'm going to do with it. The point is to test xUnit, nUnit, and MSTest all in one application. I've added a DLL project to the MVC project, so I can put in some silly methods that I can try testing with xUnit, nUnit, and MSTest. I just want to know if this is feasible.

## Track in Issues

I've added some issues to track adding and testing xUnit (just finished), MSTest, and nUnit. (Note: I've never written an nUnit unit test before, so this will be new for me.)