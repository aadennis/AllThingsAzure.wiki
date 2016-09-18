Prefer the Azure Resource Manager deployment model to the ASM... which is so unloved, Microsoft refer to it as the Classic Model.
The functions available to the ARM model can generally be distinguished by the use of RM in the name.
For example, this is the ARM function for creating a VM...
[New-AzureRmVm](https://msdn.microsoft.com/en-us/library/mt603754.aspx) 

, but there is also a ASM equivalent:
[New-AzureVM](https://msdn.microsoft.com/en-us/library/azure/dn495254.aspx)

For some one-off actions, it might be easier to use the Azure CLI actions. For example, a number of MSDN examples use the service "ContosoService"... but no indication of which function to use to create such a service. Thej New-AzureVM link above is such a case. But this [CLI reference](https://azure.microsoft.com/en-gb/documentation/articles/virtual-machines-command-line-tools/#commands-to-manage-your-classic-virtual-machines) seems pretty useful for that [search for `azure service create name`].

Helpful note on quick and dirty creation  [Quick and dirty VM](http://stackoverflow.com/questions/27530596/creating-a-vm-in-azure-using-powershell)here.

