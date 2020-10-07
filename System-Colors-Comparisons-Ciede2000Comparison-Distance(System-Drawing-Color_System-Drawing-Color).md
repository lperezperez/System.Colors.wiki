#### [System.Colors](./Home 'Home')
### [System.Colors.Comparisons](./System-Colors-Comparisons 'System.Colors.Comparisons').[Ciede2000Comparison](./System-Colors-Comparisons-Ciede2000Comparison 'System.Colors.Comparisons.Ciede2000Comparison')
## Ciede2000Comparison.Distance(System.Drawing.Color, System.Drawing.Color) Method
Gets the distance between [left](#System-Colors-Comparisons-Ciede2000Comparison-Distance(System-Drawing-Color_System-Drawing-Color)-left 'System.Colors.Comparisons.Ciede2000Comparison.Distance(System.Drawing.Color, System.Drawing.Color).left') and [right](#System-Colors-Comparisons-Ciede2000Comparison-Distance(System-Drawing-Color_System-Drawing-Color)-right 'System.Colors.Comparisons.Ciede2000Comparison.Distance(System.Drawing.Color, System.Drawing.Color).right') based on the  formula.  
```csharp
public double Distance(System.Drawing.Color left, System.Drawing.Color right);
```
#### Parameters
<a name='System-Colors-Comparisons-Ciede2000Comparison-Distance(System-Drawing-Color_System-Drawing-Color)-left'></a>
`left` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
A [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color') to compare.  
  
<a name='System-Colors-Comparisons-Ciede2000Comparison-Distance(System-Drawing-Color_System-Drawing-Color)-right'></a>
`right` [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color')  
A [System.Drawing.Color](https://docs.microsoft.com/en-us/dotnet/api/System.Drawing.Color 'System.Drawing.Color') to compare.  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
Score based on similarity, the lower the score the closer that [left](#System-Colors-Comparisons-Ciede2000Comparison-Distance(System-Drawing-Color_System-Drawing-Color)-left 'System.Colors.Comparisons.Ciede2000Comparison.Distance(System.Drawing.Color, System.Drawing.Color).left') and [right](#System-Colors-Comparisons-Ciede2000Comparison-Distance(System-Drawing-Color_System-Drawing-Color)-right 'System.Colors.Comparisons.Ciede2000Comparison.Distance(System.Drawing.Color, System.Drawing.Color).right') are.  
