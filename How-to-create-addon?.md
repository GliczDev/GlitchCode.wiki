To create an add-on you have to:
1. Create a new project which will be a class library for .NET Framework 4.8,
2. Import GlitchCode into the project,
3. Add an implementation of the IGlitchCodeAddon interface to a class. It should look something like this: 
```cs
class YourClass : IGlitchCodeAddon
{

}
```
4. Add the required Run function. Now it should look like this:
```cs
class YourClass : IGlitchCodeAddon
{
    public void Run()
    {
    
    }
}
```
**In order for it to work, you have to run it in the Run function!**