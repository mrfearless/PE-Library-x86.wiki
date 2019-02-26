# PE Functions

<details><summary markdown="span"><b>PE_OpenFile</b></summary>
*Description*: Opens a PE file (exe/dll/ocx/cpl etc), mapping it into memory for processing. 
*Notes*: Calls PE_Analyze to process the PE file. Use PE_CloseFile when finished 
*Parameters*: `lpszPEFilename`,`bReadOnly`,`lpdwPEHandle`
*Returns*: `TRUE` or `FALSE`. If `TRUE` a PE handle (`hPE`) is stored in the variable pointed to by `lpdwPEHandle`. If `FALSE`, use `PE_GetError` to get further info. 
</details>

<details><summary markdown="span"><b>PE_CloseFile</b></summary>
*Description*: Closes a PE file previously opened with `PE_OpenFile` 
*Notes*: 
*Parameters*: `hPE`
*Returns*: None 
</details>

<details><summary markdown="span"><b>PE_Analyze</b></summary>
*Description*: Process a memory mapped PE file 
*Notes*:         Can be used directly on memory region where PE is already loaded/mapped. PE_Analyze is also called by PE_OpenFile. Use PE_Finish when finished with PE file if using PE_Analyze directly. 
*Parameters*: `pPEInMemory`,`lpdwPEHandle` 
*Returns*: `TRUE` or `FALSE`. If `TRUE` a PE handle (`hPE`) is stored in the variable pointed to by `lpdwPEHandle`. If `FALSE`, use `PE_GetError` to get further info. 
</details>

<details><summary markdown="span"><b>PE_Finish</b></summary>
*Description*: Frees up hPE if PE was processed from memory directly with a call to PE_Analyze. 
*Notes*:         If PE was opened as a file via PE_OpenFile, then PE_CloseFile should be used instead of this function. 
*Parameters*: `hPE` 
*Returns*: None 
</details>

<details><summary markdown="span"><b>PE_GetError</b></summary>
*Description*: Returns error information from PE library functions that failed 
*Notes*: 
*Parameters*: None 
*Returns*: A constant value as defined in the include file under the PE Library Error codes section 
</details>

# Header Pointer Functions:

<details><summary markdown="span"><b>PE_HeaderDOS</b></summary>
*Description*: Returns a pointer to a IMAGE_DOS_HEADER structure of a PE file 
*Notes*: 
*Parameters*: `hPE` 
*Returns*: pointer to IMAGE_DOS_HEADER pointer. 
</details>

<details><summary markdown="span"><b>PE_HeaderNT</b></summary>
*Description*: Returns a pointer to a IMAGE_NT_HEADERS structure of a PE file
*Notes*: 
*Parameters*: `hPE` 
*Returns*: pointer to IMAGE_NT_HEADERS. 
</details>

<details><summary markdown="span"><b>PE_HeaderFile</b></summary>
*Description*: Returns a pointer to a IMAGE_FILE_HEADER structure of a PE file
*Notes*: 
*Parameters*: `hPE` 
*Returns*: pointer to IMAGE_FILE_HEADER. 
</details>

<details><summary markdown="span"><b>PE_HeaderOptional</b></summary>
*Description*: Returns a pointer to a IMAGE_OPTIONAL_HEADER (32/64) structure of a PE file
*Notes*: 
*Parameters*: `hPE` 
*Returns*: pointer to IMAGE_OPTIONAL_HEADER. 
</details>

<details><summary markdown="span"><b>PE_HeaderSections</b></summary>
*Description*: Returns a pointer to an array of IMAGE_SECTION_HEADER structures of a PE file
*Notes*: 
*Parameters*: `hPE` 
*Returns*: pointer to array of IMAGE_SECTION_HEADER structures 
</details>

<details><summary markdown="span"><b>PE_HeaderRich</b></summary>
*Description*: Returns a pointer to a rich signature of a PE file
*Notes:          http://bytepointer.com/articles/the_microsoft_rich_header.htm 
*Parameters*: `hPE` 
*Returns*: pointer to rich signature. 
</details>

# Section Functions:

<details><summary markdown="span"><b>PE_SectionHeaderCount</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE` 
*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionsHeaders</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE` 
*Returns*:
</details> 

<details><summary markdown="span"><b>PE_SectionHeaderByIndex</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`, `dwSectionIndex`
*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionHeaderByName</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`, `lpszSectionName`
*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionHeaderByType</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`, `dwSectionType`
*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionHeaderByAddr</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`, `dwAddress`
*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionName</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`, `dwSectionIndex`
*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionAdd</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`, `lpszSectionName`, `dwSectionSize`, `dwSectionCharacteristics`
*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionDelete</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`, lpszSectionName, dwSectionIndex
*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionInsert</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`, `lpszSectionName`, `dwSectionSize`, `dwSectionCharacteristics`, `dwSectionIndex`
*Returns*: 
</details>

<details><summary markdown="span"><b>PE_SectionMove</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`, `lpszSectionName`, `dwSectionIndex`, `lpszSectionNameToMoveTo`, `dwSectionIndexToMoveTo`
*Returns*: 
</details>

# Import Functions

<details><summary markdown="span"><b>PE_ImportDirectoryTable</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`
*Returns*: 
</details>

<details><summary markdown="span"><b>PE_ImportLookupTable</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`, `dwImportDirectoryEntryIndex`, `lpdwImportCount`
*Returns*: 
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
*Description*: 
*Notes*:         
*Parameters*: `hPE`
*Returns*: 
</details>

<details><summary markdown="span"><b>PE_ImportDirectoryEntryDLL</b></summary>
*Description*: 
*Notes*:         
*Parameters*: `hPE`, `dwImportDirectoryEntryIndex`
*Returns*: 
</details>

# Common Info Functions:

PE_RichSignatureDecode,hPE,lpdwDecodedRichSignature,lpdwSize
PE_Machine,hPE
PE_Characteristics,hPE
PE_LinkerVersion,hPE
PE_AddressOfEntryPoint,hPE
PE_ImageBase,hPE
PE_SizeOfImage,hPE
PE_CheckSum,hPE
PE_Subsystem,hPE
PE_DllCharacteristics,hPE
PE_IsDll,hPE
PE_Is64,hPE
PE_Hash,hPE,dwHashType,lpHashBytes,lpdwHashSize

# Helper Functions:
PE_RVAToOffset,hPE,dwRVA
PE_OffsetToRVA,hPE,dwOffset