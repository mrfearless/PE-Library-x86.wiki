# PE Functions

<details><summary markdown="span"><b>PE_OpenFile</b></summary>

*Description*: Opens a PE file (exe/dll/ocx/cpl etc), mapping it into memory for processing. 

*Parameters*: `lpszPEFilename`,`bReadOnly`,`lpdwPEHandle`

*Returns*: `TRUE` or `FALSE`. If `TRUE` a PE handle (`hPE`) is stored in the variable pointed to by `lpdwPEHandle`. If `FALSE`, use `PE_GetError` to get further info. 

*Notes*: Calls `PE_Analyze` to process the PE file. Use `PE_CloseFile` when finished 

</details>

<details><summary markdown="span"><b>PE_CloseFile</b></summary>

*Description*: Closes a PE file previously opened with `PE_OpenFile` 

*Parameters*: `hPE`

*Returns*: None 
</details>

<details><summary markdown="span"><b>PE_Analyze</b></summary>

*Description*: Process a memory mapped PE file 

*Parameters*: `pPEInMemory`,`lpdwPEHandle` 

*Returns*: `TRUE` or `FALSE`. If `TRUE` a PE handle (`hPE`) is stored in the variable pointed to by `lpdwPEHandle`. If `FALSE`, use `PE_GetError` to get further info. 

*Notes*: Can be used directly on memory region where PE is already loaded/mapped. `PE_Analyze` is also called by `PE_OpenFile`. Use PE_Finish when finished with PE file if using `PE_Analyze` directly. 
</details>

<details><summary markdown="span"><b>PE_Finish</b></summary>

*Description*: Frees up hPE if PE was processed from memory directly with a call to `PE_Analyze`. 

*Parameters*: `hPE` 

*Returns*: None 

*Notes*: If PE was opened as a file via `PE_OpenFile`, then `PE_CloseFile` should be used instead of this function. 
</details>

<details><summary markdown="span"><b>PE_GetError</b></summary>

*Description*: Returns error information from PE library functions that failed.

*Parameters*: None 

*Returns*: A constant value as defined in the include file under the PE Library Error codes section 
</details>

# Header Pointer Functions:

<details><summary markdown="span"><b>PE_HeaderDOS</b></summary>

*Description*: Returns a pointer to a [`IMAGE_DOS_HEADER`](https://www.nirsoft.net/kernel_struct/vista/IMAGE_DOS_HEADER.html) structure of a PE file.

*Parameters*: `hPE` 

*Returns*: pointer to [`IMAGE_DOS_HEADER`](https://www.nirsoft.net/kernel_struct/vista/IMAGE_DOS_HEADER.html). 
</details>

<details><summary markdown="span"><b>PE_HeaderNT</b></summary>

*Description*: Returns a pointer to a [`IMAGE_NT_HEADERS`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_nt_headers) structure of a PE file.

*Parameters*: `hPE` 

*Returns*: pointer to  [`IMAGE_NT_HEADERS`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_nt_headers). 
</details>

<details><summary markdown="span"><b>PE_HeaderFile</b></summary>

*Description*: Returns a pointer to a [`IMAGE_FILE_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_file_header) structure of a PE file.

*Parameters*: `hPE` 

*Returns*: pointer to [`IMAGE_FILE_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_file_header). 
</details>

<details><summary markdown="span"><b>PE_HeaderOptional</b></summary>

*Description*: Returns a pointer to a [`IMAGE_OPTIONAL_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_optional_header) (32/64) structure of a PE file.

*Parameters*: `hPE` 

*Returns*: pointer to [`IMAGE_OPTIONAL_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_optional_header)  (32bit or 64bit version) . 
</details>

<details><summary markdown="span"><b>PE_HeaderSections</b></summary>

*Description*: Returns a pointer to an array of [`IMAGE_SECTION_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_section_header) structures of a PE file.

*Parameters*: `hPE` 

*Returns*: pointer to array of [`IMAGE_SECTION_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_section_header) structures 
</details>

<details><summary markdown="span"><b>PE_HeaderRich</b></summary>

*Description*: Returns a pointer to a rich signature of a PE file.

*Notes: http://bytepointer.com/articles/the_microsoft_rich_header.htm 

*Parameters*: `hPE` 

*Returns*: pointer to rich signature. 
</details>

# Section Functions:

<details><summary markdown="span"><b>PE_SectionHeaderCount</b></summary>

*Description*: Get count of sections in PE file.

*Parameters*: `hPE` 

*Returns*: no of sections
</details>

<details><summary markdown="span"><b>PE_SectionsHeaders</b></summary>

*Description*: Returns a pointer to an array of [`IMAGE_SECTION_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_section_header) structures of a PE file.

*Parameters*: `hPE` 

*Returns*: pointer to array of [`IMAGE_SECTION_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_section_header) structures
</details> 

<details><summary markdown="span"><b>PE_SectionHeaderByIndex</b></summary>

*Description*: Get section specified by `dwSectionIndex` parameter.

*Parameters*: `hPE`, `dwSectionIndex`

*Returns*: pointer to section [`IMAGE_SECTION_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_section_header) or `NULL` if error.
</details>

<details><summary markdown="span"><b>PE_SectionHeaderByName</b></summary>

*Description*: Get section specified by `lpszSectionName` parameter.

*Parameters*: `hPE`, `lpszSectionName`

*Returns*: pointer to section [`IMAGE_SECTION_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_section_header) or `NULL` if error.
</details>

<details><summary markdown="span"><b>PE_SectionHeaderByType</b></summary>

*Description*: Get section specified by `dwSectionType` parameter.

*Parameters*: `hPE`, `dwSectionType`

*Returns*: pointer to section [`IMAGE_SECTION_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_section_header) or `NULL` if error.

*Notes*: See include file for contants used for `dwSectionType`
</details>

<details><summary markdown="span"><b>PE_SectionHeaderByAddr</b></summary>

*Description*: Get section that has RVA of `dwAddress` parameter.

*Parameters*: `hPE`, `dwAddress`

*Returns*: pointer to section [`IMAGE_SECTION_HEADER`](https://docs.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-_image_section_header) or `NULL` if error.
</details>

<details><summary markdown="span"><b>PE_SectionName</b></summary>

*Description*: Get section name for the section specified by `dwSectionIndex` parameter.

*Parameters*: `hPE`, `dwSectionIndex`

*Returns*: pointer to zero terminated string containing the section name or `NULL` if error.
</details>

<details><summary markdown="span"><b>PE_SectionAdd</b></summary>

*Description*:

*Parameters*: `hPE`, `lpszSectionName`, `dwSectionSize`, `dwSectionCharacteristics`

*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionDelete</b></summary>

*Description*:

*Parameters*: `hPE`, lpszSectionName, dwSectionIndex

*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionInsert</b></summary>

*Description*:

*Parameters*: `hPE`, `lpszSectionName`, `dwSectionSize`, `dwSectionCharacteristics`, `dwSectionIndex`

*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionMove</b></summary>

*Description*: 

*Parameters*: `hPE`, `lpszSectionName`, `dwSectionIndex`, `lpszSectionNameToMoveTo`, `dwSectionIndexToMoveTo`

*Returns*: 
</details>

# Import Functions

<details><summary markdown="span"><b>PE_ImportDirectoryTable</b></summary>

*Description*: Get pointer to ImportDirectoryTable.

*Parameters*: `hPE`

*Returns*: pointer to ImportDirectoryTable or `NULL` if error.
</details>

<details><summary markdown="span"><b>PE_ImportLookupTable</b></summary>

*Description*: Get pointer to Import Lookup Table (array of `DWORD` values) for the specified ImportDirectoryTable entry `dwImportDirectoryEntryIndex`

*Parameters*: `hPE`, `dwImportDirectoryEntryIndex`, `lpdwImportCount`

*Returns*: pointer to Import Lookup Table, or `NULL`
</details>

<details><summary markdown="span"><b>PE_ImportHintNameTable</b></summary>

*Description*: 

*Notes*: 

*Parameters*: `hPE`

*Returns*: 
</details>

<details><summary markdown="span"><b>PE_ImportAddressTable</b></summary>

*Description*: 

*Notes*:

*Parameters*: `hPE`

*Returns*: 
</details>

<details><summary markdown="span"><b>PE_ImportDirectoryEntryCount</b></summary>

*Description*: Get count of ImportDirectoryTable entries.

*Parameters*: `hPE`

*Returns*: count of ImportDirectoryTable entries or 0
</details>

<details><summary markdown="span"><b>PE_ImportDirectoryEntryDLL</b></summary>

*Description*: Get DLL name for specified ImportDirectoryTable Entry `dwImportDirectoryEntryIndex`

*Parameters*: `hPE`, `dwImportDirectoryEntryIndex`

*Returns*: pointer to zero terminated string containing the DLL name, or `NULL`
</details>

# Common Info Functions:

<details><summary markdown="span"><b>PE_RichSignatureDecode</b></summary>

*Description*: Decodes rich signature and returns a block of memory, pointed to by the `lpdwDecodedRichSignature` parameter.  The variable  pointed to by the `lpdwSize` parameter will contain the size of the decoded rich signature on succesful return. Use `GlobalFree` once you have done with the decoded block. 

*Parameters*: `hPE`, `lpdwDecodedRichSignature`, `lpdwSize`

*Returns*: `TRUE` or `FALSE`

*Notes*: `lpdwDecodedRichSignature` can be null if you want to just return the size of the decoded rich signature in `lpdwSize`. Code adapted from Daniel Pistelli: https://ntcore.com/files/richsign.htm
</details>

<details><summary markdown="span"><b>PE_Machine</b></summary>

*Description*: Get machine id field of PE file.

*Parameters*: `hPE`

*Returns*: machine id or `0` if an error occured.
</details>

<details><summary markdown="span"><b>PE_Characteristics</b></summary>

*Description*: Get characteristics field of PE file.

*Parameters*: `hPE`

*Returns*: characteristics bit flags or `0` if an error occured.
</details>

<details><summary markdown="span"><b>PE_LinkerVersion</b></summary>

*Description*: Get major and minor linker version.

*Parameters*: `hPE`

*Returns*: in `ax` the major and minor linker version: `ah` will contain the major version number, and `al` will contain the minor version number. If an error occurs `eax` will contain `0`
</details>

<details><summary markdown="span"><b>PE_AddressOfEntryPoint</b></summary>

*Description*: Get original entry point field of PE file.

*Parameters*: `hPE`

*Returns*: OEP or `0` if an error occured.
</details>

<details><summary markdown="span"><b>PE_ImageBase</b></summary>

*Description*: Get imagebase field of PE file.

*Parameters*: `hPE`

*Returns*: For PE32, `eax` witll contain the imagebase. For PE32+ (PE64) the return is in `eax:edx`. `eax` will contain the high `DWORD` and `edx` the low `DWORD` value of the 64bit imagebase value. If an error occurs `eax` will contain `0`
</details>

<details><summary markdown="span"><b>PE_SizeOfImage</b></summary>

*Description*: Get SizeOfImage field of PE file.

*Parameters*: `hPE`

*Returns*: SizeOfImage or `0` if an error occured.
</details>

<details><summary markdown="span"><b>PE_CheckSum</b></summary>

*Description*: Get CheckSum field of PE file.

*Parameters*: `hPE`

*Returns*: CheckSum or `0` if an error occured.
</details>

<details><summary markdown="span"><b>PE_Subsystem</b></summary>

*Description*: Get SubSystem field of PE file.

*Parameters*: `hPE`

*Returns*:  SubSystem or `0` if an error occured.
</details>

<details><summary markdown="span"><b>PE_DllCharacteristics</b></summary>

*Description*: Get DllCharacteristics field of PE file.

*Parameters*: `hPE`

*Returns*: DllCharacteristics bit flags or `0` if an error occured.
</details>

<details><summary markdown="span"><b>PE_IsDll</b></summary>

*Description*: Determine if PE file is a dynamic link library (DLL) instead of an executable (EXE)

*Parameters*: `hPE`

*Returns*: `TRUE` or `FALSE`
</details>

<details><summary markdown="span"><b>PE_Is64</b></summary>

*Description*: Determine if PE file is PE32+ (PE64) or only PE32

*Parameters*: `hPE`

*Returns*: `TRUE` or `FALSE`
</details>

<details><summary markdown="span"><b>PE_Hash</b></summary>

*Description*: Hash PE file contents into buffer provided by the `lpHashBytes` parameter and return the size of returned hash bytes in the variable pointed to by the`lpdwHashSize`parameter (if not 0). `dwHashType`: `0=MD5`, `1=SHA1`, `2=SHA256`

*Parameters*: `hPE`, `dwHashType`, `lpHashBytes`, `lpdwHashSize`

*Returns*: 

*Notes*: `lpHashBytes` can be 0 if you only want to return the size via `lpdwHashSize` - for allocating the correct size of buffer of the hash to return, otherwise ensure the buffer pointed to by the `lpHashBytes` parameter is large enough for the hash type.
</details>

# Helper Functions:

<details><summary markdown="span"><b>PE_RVAToOffset</b></summary>

*Description*: convert Relative Virtual Address (`RVA`) to file offset.

*Parameters*: `hPE`, `dwRVA`

*Returns*: file offset or `0` if an error occured.
</details>

<details><summary markdown="span"><b>PE_OffsetToRVA</b></summary>

*Description*: convert file offset to Relative Virtual Address (`RVA`) .

*Parameters*: `hPE`, `dwOffset`

*Returns*: `RVA` or `0` if an error occured.
</details>
