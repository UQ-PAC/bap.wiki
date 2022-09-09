### For `libc-2.31.so`

#### Memory Accesses

| Instruction      | Status     | Comments |
| ---------------- | :--------: | -------- |
|   LDRSBWpre      |            |          |
|   LDRSBWroX      |            |          |
|   LDRSHWroX      |            |          |
|   LDRSBXui       |            |          |
|   LDPSWi         |            |          |
|   LDRSHXui       |            |          |
|   LDRSHWui       |            |          |
|   LDRSBWui       |            |          |
|   LDRSBWroW      |            |          |
|   MOVID          |            |          |
|   SWPLW          |            |          |
|   SWPAX          |            |          |
|   SWPAW          |            |          |
|   STRHHpost      |            |          |

#### Atomics

| Instruction      | Status     | Comments |
| ---------------- | :--------: | -------- |
|   STXRW          |            |          | 
|   STLXRW         |            |          | 
|   STLXRX         |            |          | 
|   STLRW          |            |          | 
|   STXRX          |            |          | 
|   LDXRW          |            |          | 
|   LDXRX          |            |          | 
|   LDAXRX         |            |          | 
|   LDAXRW         |            |          | 
|   LDADDX         |            |          | 
|   LDADDLX        |            |          | 
|   LDADDAX        |            |          | 
|   LDADDAW        |            |          | 
|   LDARW          |            |          | 
|   LDARX          |            |          | 

#### SIMD

| Instruction      | Status     | Comments |
| ---------------- | :--------: | -------- |
|  DUPv4i32gpr     |            |          |
|  DUPv16i8gpr     |            |          |
|  UMOVvi8         |            |          |
|  MOVIv2d_ns      |            |          |
|  CNTv8i8         |            |          |
|  ADDVv8i8v       |            |          |
|  MVNIv2s_msl     |            |          |
|  INSvi64gpr      |            |          |
|  BITv8i8         |            |          |
|  BSLv8i8         |            |          |
|  ADDPv2i64       |            |          |
|  UMINVv16i8v     |            |          |
|  MVNIv2i32       |            |          |
|  CMEQv16i8rz     |            |          |
|  CMEQv16i8       |            |          |
|  ADDPv16i8       |            |          |
|  UMOVvi64        |            |          |

#### Arith

[@andrewj-brown](https://github.com/andrewj-brown)
| Instruction      | Status     | Comments |
| ---------------- | :--------: | -------- |
|  SUBSWrx         | ✔️ |          | 
|  CLZWr           | ✔️ |          | 
|  SBCWr           | ✔️ |          | 
|  ADCXr           | ✔️ |          | 
|  SMULHrr         |            |          | 
|  SBCXr           | ✔️ |          | 
|  CLZXr           | ✔️ |          |

#### Special 

| Instruction      | Status     | Comments |
| ---------------- | :--------: | -------- |
|  MSR             |            |          |
|  SYSxt           |            |          |
|  XPACLRI         |            |          |
|  PRFMui          |            |          |
|  SVC             |            |          |
|  MRS             |            |          |

#### Floating Point

| Instruction      | Status     | Comments |
| ---------------- | :--------: | -------- |
|    FCVTZSSWSri   |            |          |
|    FCVTDSr       |            |          |
|    UCVTFUXSri    |            |          |
|    SCVTFUWSri    |            |          |
|    SCVTFUWDri    |            |          |
|    FSUBSrr       |            |          |
|    FSUBDrr       |            |          |
|    FNEGSr        |            |          |
|    FMOVDXHighr   |            |          |
|    FCMPSrr       |            |          |
|    FCMPSri       |            |          |
|    FCCMPDrr      |            |          |
|    FABSSr        |            |          |
|    FMOVSr        |            |          |
|    FDIVSrr       |            |          |
|    FDIVDrr       |            |          |
|    FCMPEDri      |            |          |
|    FCMPDri       |            |          |
|    FMOVSi        |            |          |
|    FADDDrr       |            |          |
|    FNEGDr        |            |          |
|    FADDSrr       |            |          |
|    FMOVDi        |            |          |
|    FCMPEDrr      |            |          |
|    FABSDr        |            |          |
|    FMOVSWr       |            |          |
|    FMOVDr        |            |          |
|    FCMPDrr       |            |          |
|    FCSELSrrr     |            |          |
|    FMULSrr       |            |          |
|    FCSELDrrr     |            |          |
|    FMULDrr       |            |          |
|    FMOVDXr       |            |          |
|    FMOVXDHighr   |            |          |
|    FMOVWSr       |            |          |
|    FMOVXDr       |            |          |



### For `cntlnm`

[@DukMastaaa](https://github.com/dukmastaaa)
| Instruction | Status | Comments |
| ----------- | :----: | -------- |
| ADDSWri | ✔️ | |
| ADDSWrs | ✔️ | |
| ADDSXri | ✔️ | |
| ADDSXrs | ✔️ | |
| ADDv2i32 | ✔️ | |
| ADDWrx | ✔️ | |
| ADDXrx | ✔️ | |
| ADDXrx64 | ✔️ | |
| ADR | ✔️ | |
| ANDSWrs | ✔️ | |
| ANDSXri | ✔️ | |
| ANDSXrs | ✔️ | |
| ANDv8i8 | ✔️ | |
| BICSWrs | ✔️ | |
| BRK | ✔️ | |
| EORv16i8 | ✔️ | |
| EORv8i8 | ✔️ | |
| EXTRWrri | ✔️ | |
| EXTv16i8 | ✔️ | |
| FMOVSWr | :heavy_minus_sign: | deal with FP later |
| FMOVWSr | :heavy_minus_sign: | as above |

[@klakelyn](https://github.com/klakelyn)
| Instruction | Status | Comments |
| ----------- | :----: | -------- |
| INSvi32gpr | ✔️ | |
| INSvi32lane | ✔️ | |
| LD2Twov16b_POST | ✔️ | |
| LDPQi | ✔️ | |
| LDPSi | ✔️ | |
| LDPWi | ✔️ | |
| LDRBBpost | ✔️ | |
| LDRBBpre | ✔️ | |
| LDRBBroW | ✔️ | |
| LDRDui | ✔️ | |
| LDRHHroW | ✔️ | |
| LDRHHroX | ✔️ | |
| LDRHHui | ✔️ | |
| LDRQroX | ✔️ | |
| LDRQui | ✔️ | |
| LDRSui | ✔️ | |
| LDRSWroX | ✔️ | |
| LDRWroX | ✔️ | |
| LDRXroW | ✔️ | |
| LDURBBi | ✔️ | |
| LDURDi | ✔️ | |
| LDURWi | ✔️ | |
| LDURXi | ✔️ | |
| LSLVWr | ✔️ | |
| LSLVXr | ✔️ | |
| LSRVWr | ✔️ | |

[@Thomas-Malcolm](https://github.com/Thomas-Malcolm)
| Instruction | Status | Comments |
| ----------- | :----: | -------- |
| MOVIv4i32 | ✔️ | |
| MOVIv8b_ns | ✔️ | |
| REV16Wr | ✔️ | |
| REVWr | ✔️ | |
| STPQi | ✔️ | |
| STPWi | ✔️ | |
| STRBBpost | ✔️ | |
| STRBBroW | ✔️ | |
| STRBBroX | ✔️ | |
| STRDui | ✔️ | |
| STRHHroX | ✔️ | |
| STRHHui | ✔️ | |
| STRQpost | ✔️ | |
| STRQroX | ✔️ | |
| STRQui | ✔️ | |
| STRWpost | ✔️ | |
| STRWroX | ✔️ | |
| STRXpost | ✔️ | |
| STRXroW | ✔️ | |
| STURDi | ✔️ | |
| STURQi | ✔️ | |
| SUBSXrx | ✔️ | |
| SUBXrx | ✔️ | |

### For empty binary (bap veri)

| Instruction | Status | Comments |
| ----------- | :----: | -------- |
| UMADDLrrr | ✔️ | |
| UMULHrr | ✔️ | |
| SMADDLrrr | ✔️ | |
| SMNEGLrrr | ✔️| |
| SMULHrr | ✔️ | |
| LDPXpre | ✔️ | |
| BFMWri   |    ~    | won't pass veri `bfm x0, x1, #15, #17`   |
| BICXrs   |        |          |
| LDURHHi  |   ✔️     |          |
| RBITXr   |    ✔️     |          |
| SBFMWri  |        |          |
| SWPLW    |        |          |
| UBFMWri  |        |          |


### For `libpthread.so`

| Instruction    |  Status  |
| -------------- | :------: |
|    SWPW       | :heavy_minus_sign:  |
|    SWPLW      | :heavy_minus_sign:  |
|    SWPAW      | :heavy_minus_sign:  |
|    LDSETW     | :heavy_minus_sign:  |
|    LDSETLW    | :heavy_minus_sign:  |
|    LDSETAW    | :heavy_minus_sign:  |
|    LDRXpost   | :heavy_minus_sign:  |
|    LDEORLX    | :heavy_minus_sign:  |
|    LDCLRW     | :heavy_minus_sign:  |
|    LDCLRLW    | :heavy_minus_sign:  |
|    LDADDX     | :heavy_minus_sign:  |
|    LDADDW     | :heavy_minus_sign:  |
|    LDADDLW    | :heavy_minus_sign:  |
|    LDADDAX    | :heavy_minus_sign:  |
|    LDADDAW    | :heavy_minus_sign:  |
|    LDADDALW   | :heavy_minus_sign:  |
|    BICXrs     | :heavy_minus_sign:  |
|    STLXRX     | :heavy_minus_sign:  |
|    LDAXRX     | :heavy_minus_sign:  |
|    BICWrs     | :heavy_minus_sign:  |
|    STXRX      | :heavy_minus_sign:  |
|    LDXRX      | :heavy_minus_sign:  |
|    LDRSHWui   | :heavy_minus_sign:  |
|    STLRW      | :heavy_minus_sign:  |
|    LDAXRW     | :heavy_minus_sign:  |
|    STLXRW     | :heavy_minus_sign:  |
|    STXRW      | :heavy_minus_sign:  |
|   LDXRW       | :heavy_minus_sign:  |
|   LDRXpre     | :heavy_minus_sign:  |
|   LDARW       | :heavy_minus_sign:  |
|  MRS          | :heavy_minus_sign:  |
|  SVC          | :heavy_minus_sign:  |

### For `libatomic.so`

(there may be overlap with empty binary section)

| Instruction    |  Status  |
| -------------- | :------: |
| ADCXr          |          |
| FDIVSrr        |          |
| FMOVSi         |          |
| FMULSrr        |          |
| LDADDALB       |          |
| LDADDALH       |          |
| LDADDALX       |          |
| LDARB          |          |
| LDARH          |          |
| LDARX          |          |
| LDAXRB         |          |
| LDAXRH         |          |
| LDCLRALB       |          |
| LDCLRALH       |          |
| LDCLRALW       |          |
| LDCLRALX       |          |
| LDEORALB       |          |
| LDEORALH       |          |
| LDEORALW       |          |
| LDEORALX       |          |
| LDSETALB       |          |
| LDSETALH       |          |
| LDSETALW       |          |
| LDSETALX       |          |
| SBCXr          |          |
| STLRB          |          |
| STLRH          |          |
| STLRX          |          |
| STLXRB         |          |
| STLXRH         |          |
| SUBSWrx        |          |
| SWPALB         |          |
| SWPALH         |          |
| SWPALW         |          |
| SWPALX         |          |


### For `libstdc++.so`

(there may be overlap with atomic section and empty binary section)


| Instruction    |  Status  |
| -------------- | :------: |
| ADDVv8i8v      |          |
| BFMWri         |          |
| BFMXri         |          |
| CLZXr          |          |
| CNTv8i8        |          |
| FADDDrr        |          |
| FCMPDrr        |          |
| FCMPEDrr       |          |
| FCMPSrr        |          |
| FCVTDSr        |          |
| FCVTZSUWDr     |          |
| FCVTZUUWDr     |          |
| FCVTZUUXDr     |          |
| FCVTZUUXSr     |          |
| FCVTZUv1i64    |          |
| FDIVDrr        |          |
| FMOVDXr        |          |
| FMOVDi         |          |
| FMOVDr         |          |
| FMOVSi         |          |
| FMOVWSr        |          |
| FMOVXDr        |          |
| FMULDrr        |          |
| FMULSrr        |          |
| FSUBDrr        |          |
| LDARB          |          |
| LDARX          |          |
| LDAXRB         |          |
| LDRHHpost      |          |
| LDRSBWroX      |          |
| LDRSBWui       |          |
| LDRSHXpost     |          |
| LDRSWpost      |          |
| LDRWpost       |          |
| LDRWpre        |          |
| LDURSBWi       |     ✔️   |
| MOVID          |          |
| MOVIv2d_ns     |          |
| MVNIv2i32      |          |
| MVNIv2s_msl    |          |
| ORRv16i8       |          |
| RBITXr         |     ✔️   |
| SCVTFUWDri     |          |
| SCVTFUXDri     |          |
| SHLd           |          |
| SMADDLrrr      |          |
| SMULHrr        |          |
| STLRB          |          |
| STLRX          |          |
| STLXRB         |          |
| STRHHpost      |          |
| STURSi         |          |
| SUBSWrx        |          |
| SWPALB         |          |
| SWPALW         |          |
| SWPALX         |          |
| UCVTFUWDri     |          |
| UCVTFUXSri     |          |
| UCVTFv1i64     |          |
| UMULHrr        |          |
