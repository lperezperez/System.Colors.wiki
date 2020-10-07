#### [System.Colors](./Home 'Home')
### [System.Colors](./System-Colors 'System.Colors').[ColorSpace](./System-Colors-ColorSpace 'System.Colors.ColorSpace')
## ColorSpace.CompareTo(System.Colors.IColorSpace) Method
Compares the current [IColorSpace](./System-Colors-IColorSpace 'System.Colors.IColorSpace') instance with another [IColorSpace](./System-Colors-IColorSpace 'System.Colors.IColorSpace') of the same type and returns an [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.  
```csharp
public int CompareTo(System.Colors.IColorSpace other);
```
#### Parameters
<a name='System-Colors-ColorSpace-CompareTo(System-Colors-IColorSpace)-other'></a>
`other` [IColorSpace](./System-Colors-IColorSpace 'System.Colors.IColorSpace')  
A [IColorSpace](./System-Colors-IColorSpace 'System.Colors.IColorSpace') instance to compare with this [IColorSpace](./System-Colors-IColorSpace 'System.Colors.IColorSpace') instance.  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A value that indicates the relative order of the objects being compared. The return value has these meanings: <list type="table">


/term>

>Description</description>



han zero</term>

>This instance precedes <paramref name="other" /> in the sort order.</description>



term>

>This instance occurs in the same position in the sort order as <paramref name="other" />.</description>



r than zero</term>

>This instance follows <paramref name="other" /> in the sort order.</description>


</list>  
