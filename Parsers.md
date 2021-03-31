
## Parsers

The following are parsers used in Kuiper project, some are custom built, and others have been modified to output the results in a compliant format in order to integrate it with Kuiper and some have been heavily modified to make it compatible with Kuiper.

Parser 			|Author
-----------------   	| -------------
Amcache			|[Willi Ballenthin](https://github.com/williballenthin/python-registry/blob/master/samples/amcache.py)
AppCompatFlags      	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
Bam                 	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
BrowserHistory      	|[Saleh Muhaysin](https://github.com/salehmuhaysin/BrowserHistory_ELK)
ComputerName        	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
CSV                 	|Custom by Saleh Muhaysin
DHCP                	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
Events              	|[Omer BenAmram](https://github.com/omerbenamram/evtx)
InstalledApp        	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
InstalledComponents 	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
Jumplist            	|[Saleh Muhaysin](https://github.com/salehmuhaysin/JumpList_Lnk_Parser)
LastVisitedMRU      	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
LaunchTracing       	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
LNK                 	|[Saleh Muhaysin](https://github.com/salehmuhaysin/JumpList_Lnk_Parser)
MFT_parser          	|[Omer BenAmram](https://github.com/omerbenamram/mft)
MuiCache            	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
OpenSaveMRU         	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
PowerShellHistory   	|Custom by Saleh Muhaysin
Prefetch            	|[MBromiley](https://github.com/bromiley/tools/tree/master/win10_prefetch)
ProfileList         	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
Recyclebin          	|Custom by Muteb Alqahtani
RUA                 	|[davidpany](https://github.com/davidpany/WMI_Forensics)
RunMRU              	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
sccm_parser         	|Custom by Muteb Alqahtani & [AbdulRhman Alfaifi](https://twitter.com/A__ALFAIFI)
Scheduled Tasks     	|Custom by Muteb Alqahtani
Services            	|Custom by Saleh Muhaysin
Shellbags           	|[Willi Ballenthin](https://github.com/williballenthin/shellbags)
ShellExtensions     	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
Shimcache           	|[MANDIANT](https://github.com/mandiant/ShimCacheParser)
Srum                	|[Saleh Muhaysin](https://github.com/salehmuhaysin/SRUM_parser)
Sysinternals        	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
TerminalServerClient	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
TimeZoneInformation 	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
TypedUrls           	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
Uninstall           	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
UserAssist          	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
UsnJrnl             	|[PoorBillionaire](https://github.com/PoorBillionaire/USN-Journal-Parser)
WER                 	|Custom by Muteb Alqahtani & [AbdulRhman Alfaifi](https://twitter.com/A__ALFAIFI)
WMI_Persistence     	|[davidpany](https://github.com/davidpany/WMI_Forensics)
WordWheelQuery      	|[Muteb Alqahtani](https://github.com/muteb/RegSkewer)
mem_cmdline		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_pslist		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_timeliner		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_virtMap		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_vadInfo		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_symlink		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_userAssist		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_hiveList		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_ProcessPrivs	|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_netScan		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_mutantScan		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_Modules		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_ModScan		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_handles		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_ProcessSID		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_FileScan		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_envars		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_info		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_SSDT		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
mem_dlllist		|[Volatility3](https://github.com/volatilityfoundation/volatility3)
IIS_Compare	        |[Omar Alabdulwahab](https://github.com/Oalabdulwahab/Ichnaea-IIS-Config-Compare)
IIS_Modules		|[Omar Alabdulwahab](https://github.com/Oalabdulwahab/Ichnaea-IIS-Modules-Parser)
IIS_Sites		|[Omar Alabdulwahab](https://github.com/Oalabdulwahab/Ichnaea-IIS-Sites-Parser)
RecentFileCache		|[Ahmed Alghamdi](https://github.com/dev-x20/RecentFileCacheParser)
CertUtilParser		|[AbdulRhman Alfaifi](https://github.com/AbdulRhmanAlfaifi/CryptnetURLCacheParser)




To add your own parser on Kuiper, read documentation [Add Custom Parser](https://github.com/DFIRKuiper/Kuiper/wiki/Add-Custom-Parser)

