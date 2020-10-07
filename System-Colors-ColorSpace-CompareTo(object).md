#### [System.Colors](./Home 'Home')
### [System.Colors](./System-Colors 'System.Colors').[ColorSpace](./System-Colors-ColorSpace 'System.Colors.ColorSpace')
## ColorSpace.CompareTo(object) Method
Compares the current [IColorSpace](./System-Colors-IColorSpace 'System.Colors.IColorSpace') instance with another [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') of the same type and returns an [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.  
```csharp
public int CompareTo(object obj);
```
#### Parameters
<a name='System-Colors-ColorSpace-CompareTo(object)-obj'></a>
`obj` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
An [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') to compare with this instance.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A value that indicates the relative order of the objects being compared. The return value has these meanings: <list type="table">


/term>

>Description</description>



han zero</term>

>This instance precedes <paramref name="obj" /> in the sort order.</description>



term>

>This instance occurs in the same position in the sort order as <paramref name="obj" />.</description>



r than zero</term>

>This instance follows <paramref name="obj" /> in the sort order.</description>


</list>  
#### Exceptions
[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
[obj](#System-Colors-ColorSpace-CompareTo(object)-obj 'System.Colors.ColorSpace.CompareTo(object).obj') is not the same type as this instance.  
