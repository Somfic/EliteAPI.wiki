# Getting started

## Prerequisites
```
Visual studio
Elite: Dangerous (PC)
```

## Installing
You can install this library in a number of different ways.

##### Nuget
Use the nuget package manager console.

```Install-Package EliteAPI```

##### Nuget package manager
Available in the nuget package manager via Visual Studio. 
Simply search for ***EliteAPI***.

##### Github
You can find the latest release [here](https://github.com/EliteAPI/EliteAPI/releases). 
Download the .dll file and reference it to your Visual Studio project.

## API examples
The API works with the .NET language C#.

### Message on docking
Now to the fun part. Make sure you've ran Elite: Dangerous at least once before continuing.

First, add the namespace to your class.
```csharp
using EliteAPI;
```
Then create a new `EliteDangerousAPI` object.
```csharp
EliteDangerousAPI EliteAPI = new EliteDangerousAPI();
```
Since `EliteDangerousAPI` needs a reference to the directory that contains the PlayerJournals, we have to pass it a `DirectoryInfo` object. Usually, the Player Journal folder is located in `C:\Users\%username%\Saved Games\Frontier Developments\Elite Dangerous`.
```csharp
DirectoryInfo playerJournalFolder = new DirectoryInfo(
$@"C:\Users\{Environment.UserName}\Saved Games\Frontier Developments\Elite Dangerous");

EliteDangerousAPI EliteAPI = new EliteDangerousAPI( playerJournalFolder );
```
Now that we are hooked to the API, we can setup the events that we want to get information about. Let's say we want to know when the player docks at a station. Simply hook into its event and create a method for it. After that start the API.
```csharp
DirectoryInfo playerJournalFolder = new DirectoryInfo(
$@"C:\Users\{Environment.UserName}\Saved Games\Frontier Developments\Elite Dangerous");

EliteDangerousAPI EliteAPI = new EliteDangerousAPI( playerJournalFolder );

EliteAPI.DockedEvent += EliteAPI_DockedEvent;

EliteAPI.Start();
```
```csharp
private static void EliteAPI_DockedEvent(object sender, DockedInfo e)
{
     //This method will be ran every time the player docks.
}
```
Now if you want to display the station's name for example, you can use the `DockedInfo` object.
```csharp
private static void EliteAPI_DockedEvent(object sender, DockedInfo e)
{
     //This method will be ran every time the player docks.
     Console.WriteLine($"Docked at {e.StationName}.");
}
```
### Check whether the landing gear is down
Again, we start with hooking into the API.
```csharp
DirectoryInfo playerJournalFolder = new DirectoryInfo(
$@"C:\Users\{Environment.UserName}\Saved Games\Frontier Developments\Elite Dangerous");

EliteDangerousAPI EliteAPI = new EliteDangerousAPI( playerJournalFolder );

EliteAPI.Start();
```
Then, you can access the `EliteAPI.Status.LandingGear` field.
```csharp
switch (EliteAPI.Status.LandingGear) {
     case true:
          Console.WriteLine("The landing gear is down!");
          break;
          
     case false:
          Console.WriteLine("That gear ain't down, chief.");
          break;
}
```
Simple as that.