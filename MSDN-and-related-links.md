Prefer the Azure Resource Manager deployment model to the ASM... which is so unloved, Microsoft refer to it as the Classic Model.
The functions available to the ARM model can generally be distinguished by the use of RM in the name.
For example, this is the ARM function for creating a VM...
[New-AzureRmVm](https://msdn.microsoft.com/en-us/library/mt603754.aspx) 

, but there is also a ASM equivalent:
[New-AzureVM](https://msdn.microsoft.com/en-us/library/azure/dn495254.aspx)
