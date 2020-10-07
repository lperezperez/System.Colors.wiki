#### [System.Colors](./Home 'Home')
### [System.Colors.Comparisons](./System-Colors-Comparisons 'System.Colors.Comparisons').[IColorSpaceComparison](./System-Colors-Comparisons-IColorSpaceComparison 'System.Colors.Comparisons.IColorSpaceComparison')
## IColorSpaceComparison.Distance(System.Colors.IColorSpace, System.Colors.IColorSpace) Method
Gets the distance between [left](#System-Colors-Comparisons-IColorSpaceComparison-Distance(System-Colors-IColorSpace_System-Colors-IColorSpace)-left 'System.Colors.Comparisons.IColorSpaceComparison.Distance(System.Colors.IColorSpace, System.Colors.IColorSpace).left') and [right](#System-Colors-Comparisons-IColorSpaceComparison-Distance(System-Colors-IColorSpace_System-Colors-IColorSpace)-right 'System.Colors.Comparisons.IColorSpaceComparison.Distance(System.Colors.IColorSpace, System.Colors.IColorSpace).right') based on a specific distance metric formula.  
```csharp
double Distance(System.Colors.IColorSpace left, System.Colors.IColorSpace right);
```
#### Parameters
<a name='System-Colors-Comparisons-IColorSpaceComparison-Distance(System-Colors-IColorSpace_System-Colors-IColorSpace)-left'></a>
`left` [IColorSpace](./System-Colors-IColorSpace 'System.Colors.IColorSpace')  
An [IColorSpace](./System-Colors-IColorSpace 'System.Colors.IColorSpace') to compare.  
  
<a name='System-Colors-Comparisons-IColorSpaceComparison-Distance(System-Colors-IColorSpace_System-Colors-IColorSpace)-right'></a>
`right` [IColorSpace](./System-Colors-IColorSpace 'System.Colors.IColorSpace')  
An [IColorSpace](./System-Colors-IColorSpace 'System.Colors.IColorSpace') to compare.  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
Score based on similarity, the lower the score the closer that [left](#System-Colors-Comparisons-IColorSpaceComparison-Distance(System-Colors-IColorSpace_System-Colors-IColorSpace)-left 'System.Colors.Comparisons.IColorSpaceComparison.Distance(System.Colors.IColorSpace, System.Colors.IColorSpace).left') and [right](#System-Colors-Comparisons-IColorSpaceComparison-Distance(System-Colors-IColorSpace_System-Colors-IColorSpace)-right 'System.Colors.Comparisons.IColorSpaceComparison.Distance(System.Colors.IColorSpace, System.Colors.IColorSpace).right') are.  
