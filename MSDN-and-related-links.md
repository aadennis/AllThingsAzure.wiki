Prefer the Azure Resource Manager deployment model to the ASM... which is so unloved, Microsoft refer to it as the Classic Model.
The functions available to the ARM model can generally be distinguished by the use of RM in the name.
For example, this is the ARM function for creating a VM...
[New-AzureRmVm](https://msdn.microsoft.com/en-us/library/mt603754.aspx) 

, but there is also a ASM equivalent:
[New-AzureVM](https://msdn.microsoft.com/en-us/library/azure/dn495254.aspx)

For some one-off actions, it might be easier to use the Azure CLI actions. For example, a number of MSDN examples use the service "ContosoService"... but no indication of which function to use to create such a service. Thej New-AzureVM link above is such a case. But this [CLI reference](https://azure.microsoft.com/en-gb/documentation/articles/virtual-machines-command-line-tools/#commands-to-manage-your-classic-virtual-machines) seems pretty useful for that [search for `azure service create name`].

Helpful note on quick and dirty creation  [here](http://stackoverflow.com/questions/27530596/creating-a-vm-in-azure-using-powershell)... well I thought it was until I got this as an example error:

`New-AzureQuickVM : BadRequest: The storage account with the name denrg1415 as specified in the VHD URI https://denrg1415.blob.core.windows.net/vhds/tyty-Den22-2016-9-18-20-57-29-508-0.vhd does not exists in `
`the current subscription 91bffbd0-7a38-498e-b512-9b5af8e9f479.`
`OperationID : 'a153108249f6089990552f23e3609644'`
`At line:1 char:1`
`+ New-AzureQuickVM -Windows -name "Den22" -ImageName $VMImage -Password ...`
`+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~`
    `+ CategoryInfo          : CloseError: (:) [New-AzureQuickVM], ComputeCloudException`
    `+ FullyQualifiedErrorId : Microsoft.WindowsAzure.Commands.ServiceManagement.IaaS.PersistentVMs.NewQuickVM`

So yes I daresay there is an easy answer... but nothing black and white in google so far.
This, btw, was the offending command line:

`$VMImage = "fb83b3509582419d99629ce476bcb5c8__SQL-Server-2014-SP1-12.0.4100.1-Std-ENU-Win2012R2-cy15su05"`
`$myVMName = "xxxx"`
`$myAdminName ="xxxxx"`
`$myAdminPwd ="xxxxx"`

`New-AzureQuickVM -Windows -name "Den22" -ImageName $VMImage -Password $myAdminPwd -AdminUsername $myAdminName -Location "East US"`

MSDN on [new-quick](https://msdn.microsoft.com/en-us/library/azure/dn495183.aspx)

[MSDN "Backups"](https://azure.microsoft.com/en-us/blog/vm-image-blog-post) on "backups" in Azure Classic. https://azure.microsoft.com/en-us/blog/vm-image-blog-post/


[This](https://azure.microsoft.com/en-gb/documentation/articles/virtual-machines-windows-classic-create-powershell/) is the page that tries to show the Azure Classic VM steps with which I started yesterday.
