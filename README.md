# jxrlib

### About this fork
The goal of this project is to fix problems caused by corrupted JXRs. This was 
created experimentally after including the JXR plugin in the 
[KImageFormats](https://invent.kde.org/frameworks/kimageformats) on 
[oss-fuzz](https://github.com/google/oss-fuzz/tree/master/projects/kimageformats) 
as I was unable to find a maintained JXR library.
Although it is a little-known format, it is currently supported by Windows and 
other Microsoft programs for both reading and writing.

The changes were tested with the 
[T.834 JXR Conformance Suite](http://handle.itu.int/11.1002/2000/10648) 
using KImageFormat's JXR plugin. The test is therefore partial but includes 
all the most common formats.

### Changelog

> [!note]
> Versions are tagged on Git only after OSS-Fuzz has confirmed that the issue has been resolved.

- V1.4.8; 2026/12/09
  - Check `readIndexTable()` return value in `StrIODecInit`
  - Fix NULL read in `StrIODecTerm` when `ImageStrDecInit` fails early
- V1.4.7; 2026/11/12
  - Fix huge memory allocation for an oversized planar alpha plane in `WMPhotoValidate`
  - Reject plane size claims beyond 2^28 per side in `ReadWMIHeader`
  - Fix stale stream position on decoder re-init in `PKImageDecode_Copy_WMP`
- V1.4.6; 2026/11/06
  - Fix out-of-bounds READ of the LP quantizer in `DecodeMacroblockLowpass` (#67)
- V1.4.5; 2026/11/03
  - Fix Null-dereference READ in `freeQuantizer`/`freeTileInfo` (OSS Fuzz [580512307](https://issues.oss-fuzz.com/issues/580512307))
  - Fix Unknown READ in `PKImageDecode_Copy_WMP` (OSS Fuzz [581106298](https://issues.oss-fuzz.com/issues/581106298))
  - Fix memory leak in `ImageStrDecInit` and `PKCodecFactory_CreateDecoderFromFile` (OSS Fuzz [580551353](https://issues.oss-fuzz.com/issues/580551353))
  - Fix floating-point-exception in `PKImageDecode_Copy_WMP` (OSS Fuzz [580406206](https://issues.oss-fuzz.com/issues/580406206))
  - Fix caption type conversion in `ParsePFDEntry` (byte captions to `LPWSTR`, ASCII captions as `LPSTR`)
- V1.4.4; 2026/10/09
  - Fix potential `size_t` overflow in the memory allocation limit check of `calloc_lim`
- V1.4.3; 2026/09/02
  - `tmpnam` security mitigations:
    - Use a local buffer instead of its internal one
    - Fail to open file if it exists (requires C11)
- V1.4.2; 2026/07/07
  - Fix buffer overflow in `outputNChannel` (OSS Fuzz [532002884](https://issues.oss-fuzz.com/issues/532002884))
- V1.4.1; 2026/06/03
  - Fix Use-of-uninitialized-value in `ReadContainer` (OSS Fuzz [517870853](https://issues.oss-fuzz.com/issues/517870853))
- V1.4.0; 2026/05/29
  - Support for memory allocation limit via `PKAlloc_SetLimit` / `PKAlloc_GetLimit` API
  - Added `PKLibJxr_GetVersion` API to get library version
  - Unmaintained ASM X86 code moved to `Unmaintained` folder (it should not be used)
  - Fix memory leaks (OSS Fuzz [396171604](https://issues.oss-fuzz.com/issues/396171604), [511636124](https://issues.oss-fuzz.com/issues/511636124))
  - Fix crash in `PKImageDecode_Copy_WMP` (testcase `s957297735_f50_tp5-testcard_gray16.jxr`)
  - Fix issues found by github Security and quality
- V1.3.8; 2026/05/21
  - Fix DPI conversion accuracy in BMPs
  - Fix compilation error using GCC 15.2
- V1.3.7; 2026/05/13
  - Fix Invalid-enum-value in `ParsePFDEntry` (OSS Fuzz [511393476](https://issues.oss-fuzz.com/issues/511393476))
- V1.3.6; 2026/05/07
  - Fix Use-of-uninitialized-value in `PKFormatConverter_InitializeConvert` (OSS Fuzz [506459298](https://issues.oss-fuzz.com/issues/506459298))
  - Fix Use-of-uninitialized-value in `ReadWMIHeader` (OSS Fuzz [508365265](https://issues.oss-fuzz.com/issues/508365265))
  - Fix buffer read overflow in `ReadContainer`
- V1.3.5; 2026/04/29
  - Changelog updated with list of fixed issues
  - Fix some compiler warnings
- V1.3.4; 2026/04/27
  - Fix memory leaks in `PKImageDecode_Copy_WMP` (OSS Fuzz [396171610](https://issues.oss-fuzz.com/issues/396171610))
  - Fix Null-dereference READ in `invTransformMacroblock` (OSS Fuzz [506921661](https://issues.oss-fuzz.com/issues/506921661))
- V1.3.3; 2026/04/20
  - Fix memory leak when `Caption` metadata is present (OSS Fuzz [396172316](https://issues.oss-fuzz.com/issues/396172316))
- V1.3.2; 2026/04/13
  - Fix Abrt in `ImageStrDecTerm` (OSS Fuzz [497787225](https://issues.oss-fuzz.com/issues/497787225))
- V1.3.1; 2025/10/23
  - First release with multiple security fixes
    - OSS Fuzz [404307109](https://issues.oss-fuzz.com/issues/404307109), 
      [379254062](https://issues.oss-fuzz.com/issues/379254062),
      [378836895](https://issues.oss-fuzz.com/issues/378836895),
      [377965577](https://issues.oss-fuzz.com/issues/377965577),
      [373025984](https://issues.oss-fuzz.com/issues/373025984),
      [373025974](https://issues.oss-fuzz.com/issues/373025974),
      [372598913](https://issues.oss-fuzz.com/issues/372598913),
      [372547401](https://issues.oss-fuzz.com/issues/372547401),
      [372524130](https://issues.oss-fuzz.com/issues/372524130)
    - Others not tracked via online systems
    - Should also fixes [CVE-2019-12212](https://nvd.nist.gov/vuln/detail/CVE-2019-12212)
  - Fix compilation error on macOS
  - Sources converted to UTF-8 encoding

### JPEG XR Format
JPEG XR is a still image format based on
technology originally developed by Microsoft under the name HD Photo (formerly
Windows Media™ Photo). The JPEG XR format is similar, but not identical, to the
HD Photo/Windows Media™ Photo format.

The JPEG XR format replaces the HD Photo/Windows Media™ Photo format in both
Windows 8 and the Windows Image Component (WIC). WIC accompanies the Internet
Explorer 10 redistributable packages for down-level versions of Windows.
Some “Windows Media™ Photo” (WMP) naming conventions are still used internally
with this release of the DPK.

JPEG XR files use the .jxr extension.  Applications that support the JPEG XR
file format should recognize and decode HD Photo/Windows Media™ Photo
.hdp/.wdp files, but only offer to create files with the .jxr extension.

### JPEG XR Image Coding Specification
The JPEG XR Image Coding Spectification provides a detailed specification of the 
compression encoder and decoder algorithms plus the detailed structure of the 
compressed data (elementary) bit stream.  This document is designed to be used in 
conjunction with the included source code.  If you find instances where the code 
differs from the documentation, the code implementation should be used as the 
reference.

The JPEG XR Image Coding Spectification is an international standard and is
available at: http://www.itu.int/rec/T-REC-T.832 while the reference software is
available at: http://www.itu.int/rec/T-REC-T.835.

### Status of JPEG XR implementation
"JPEGXR_DPK_1.0.doc" documents the contents of this porting kit, the usage of 
the command line file conversion utilities (JXREncApp.exe and JXRDecApp.exe), and 
technical details of the API's and data structures between these sample command 
line applications and the core codec.

The code and documentation in this release represent the final design and 
specification of the 1.0 bit stream, and can be used as the reference for final 
implementations of encoders and decoders for JPEG XR.

This release of the DPK has received extensive testing of all the various pixel 
formats, encoder options and modes of operation.  We are confident that most errors 
and other bugs have been resolved.  Any code bugs, documentation errors or other 
discrepancies found in this release candidate should be reported to Microsoft as 
promptly as possible.  These can be submitted to hdview@microsoft.com.

This DPK provides basic support for big endian architectures.  We have 
successfully tested the encoder and decoder using a big endian processor.  This 
support is provided as a starting reference to be adapted to the specific 
platform and hardware architecture of the target system.

### Contact Information
For any and all technical questions or feedback about any part of this Device
Porting Kit, including the documentation, please send email to:

  hdview@microsoft.com

We will respond as promptly as possible with answers to your questions.

Additional information, best practices, tools, utilities, sample code, sample 
image content, links to additional resources and community discussion can 
currently be found at http://hdview.wordpress.com/.

#### The Microsoft JPEG XR Development Team
### Interesting links
[JPEG XR Updates](https://hdview.wordpress.com/2013/05/30/jpegxr-updates/)

[JPEG XR Photoshop Plugin and Source Code](https://hdview.wordpress.com/2013/04/11/jpegxr-photoshop-plugin-and-source-code/)
