|![ref1]<a name="chmtopic1"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|ProfDpClass Namespace|
||
| :- |
Namespace for assembly ProfDpClass that implements a PROFIBUS Class 1 and 2 Master. 
# ![ref1]**Classes**

|**  |**Class**|**Description**|
| :- | :- | :- |
| |[MProfDp](#chmtopic2)|Class that implements a PROFIBUS Class 1 and 2 Master. |
| |[MProfDp.CMProfDpException](#chmtopic31)|Exception class, creates special exceptions for [MProfDp](#chmtopic2). |
| |[MProfDp.MDpData](#chmtopic43)|Data class for setting and receiving cyclic PROFIBUS DP information with members [MDPOpenSlave(Byte, MProfDp.MDpData, Int32, Int16)](#chmtopic21), [MDPReadSlaveData(Byte, Boolean, MProfDp.MDpData)](#chmtopic23) and [MDPWriteSlaveData(Byte, Byte\[\])](#chmtopic26). |
| |[MProfDp.MDpeAddAddrParam](#chmtopic62)|DPE definition of the additional address parameter structure |
| |[MProfDp.MDpeReqBase](#chmtopic77)|Definition of the request data (base class) in [MDPESendRequest(MProfDp.MDpeReqBase)](#chmtopic18). |
| |[MProfDp.MDpeReqMASC2Abort](#chmtopic83)|Data structure for DPE abort request |
| |[MProfDp.MDpeReqMASC2Init](#chmtopic90)|Data structure for DEP init request |
| |[MProfDp.MDpeReqMASC2Reset](#chmtopic103)|Data structure for DPE reset request |
| |[MProfDp.MDpeReqMASC2Transport](#chmtopic108)|Data structure for DPE data transport request |
| |[MProfDp.MDpeReqMASCXRead](#chmtopic116)|Data structure for DPE read request |
| |[MProfDp.MDpeReqMASCXWrite](#chmtopic124)|Data structure for DPE write request |
| |[MProfDp.MDpeRespBase](#chmtopic132)|Definition of the response data (base class) received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespConfNegBase](#chmtopic138)|Data structure for DPE negative confirmation (base class), received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMASC1IndiFault](#chmtopic146)|Data structure for DPE MASC1 fault indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMASC1IndiReject](#chmtopic152)|Data structure for DPE MASC1 reject indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMASC1IndiStarted](#chmtopic158)|Data structure for DPE MASC1 started indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMASC1IndiStopped](#chmtopic163)|Data structure for DPE MASC1 stopped indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSAC2ConfInitNeg](#chmtopic168)|Data structure for DPE MASC2 init negative confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSAC2ConfInitPos](#chmtopic173)|Data structure for DPE MASC2 init positive confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSAC2ConfReset](#chmtopic186)|Data structure for DPE MASC2 reset confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSAC2ConfTransNeg](#chmtopic191)|Data structure for DPE MASC2 data transport negative confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSAC2ConfTransPos](#chmtopic196)|Data structure for DPE MASC2 data transport positive confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSAC2IndiAbort](#chmtopic202)|Data structure for DPE MASC2 abort indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSAC2IndiClosed](#chmtopic211)|Data structure for DPE MASC2 closed indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSAC2IndiFault](#chmtopic216)|Data structure for DPE MASC2 fault indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSAC2IndiReject](#chmtopic221)|Data structure for DPE MASC2 reject indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSACXConfReadNeg](#chmtopic227)|Data structure for DPE MASC1+2 read negative confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSACXConfReadPos](#chmtopic232)|Data structure for DPE MASC1+2 read positive confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSACXConfWriteNeg](#chmtopic238)|Data structure for DPE MASC1+2 write negative confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpeRespMSACXConfWritePos](#chmtopic243)|Data structure for DPE MASC1+2 write positive confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
| |[MProfDp.MDpResultBase](#chmtopic250)|Base class for PROFIBUS DP result data, received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). |
| |[MProfDp.MDpResultChangeAddress](#chmtopic257)|Class for result data of [MDPChangeAddress(Byte, Byte, Int16)](#chmtopic9), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). |
| |[MProfDp.MDpResultCloseSlave](#chmtopic262)|Class for result data of [MDPCloseSlave(Byte, Int16)](#chmtopic11), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). |
| |[MProfDp.MDpResultGetCfg](#chmtopic267)|Class for result data of [MDPGetCfg(Byte, Int16)](#chmtopic19), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). |
| |[MProfDp.MDpResultIdent](#chmtopic273)|Class for result data of [MDPIdentifySlave(Byte, Boolean, Int16)](#chmtopic20), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). |
| |[MProfDp.MDpResultOpenSlave](#chmtopic279)|Class for result data of [MDPOpenSlave(Byte, MProfDp.MDpData, Int32, Int16)](#chmtopic21), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). |
| |[MProfDp.MDpResultSendPrm](#chmtopic284)|Class for result data of [MDPSendPrm(Byte, Byte\[\], Byte\[\], Int16)](#chmtopic24), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). |
# ![ref1]**Delegates**

|**  |**Delegate**|**Description**|
| :- | :- | :- |
| |[MProfDp.DDPEventDP](#chmtopic40)|Delegate for [MDPEventDPE](#chmtopic30) event. |
| |[MProfDp.DDPEventDPCycle](#chmtopic41)|Delegate for [MDPEventDPCycle](#chmtopic29) event. |
| |[MProfDp.DDPEventDPE](#chmtopic42)|Delegate for [MDPEventDPE](#chmtopic30) event. |
# ![ref1]**Enumerations**

|**  |**Enumeration**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeFaultCodes](#chmtopic75)|DPE codes for fault reasons (MSAC1) in [MProfDp.MDpeRespMASC1IndiFault](#chmtopic146) Class. |
| |[MProfDp.MDpeRejectCodes](#chmtopic76)|DPE codes for reject reasons in [MProfDp.MDpeRespMSAC2IndiReject](#chmtopic221) and [MProfDp.MDpeRespMASC1IndiReject](#chmtopic152) Classes. |
| |[MProfDp.MDpResult](#chmtopic249)|Possible Result codes of the [MProfDp](#chmtopic2) Methodes (normally generated as exception [MProfDp.CMProfDpException](#chmtopic31)) |

!

<a name="chmbookmark1"></a>Send comments on this topic to <a name="chmbookmark2"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|![ref1]<a name="chmtopic2"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp Class|
|[Members](#chmtopic3)  [See Also](#chmbookmark3)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MProfDp : [IDisposable](http://msdn2.microsoft.com/en-us/library/aax125c9)|
# **Remarks**
All events ([MDPEventDP](#chmtopic28), [MDPEventDPE](#chmtopic30) and [MDPEventDPCycle](#chmtopic29)) are generated by a different thread. Make sure all functions called from these events are thread safe. 
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `**ProfDpClass.MProfDp**
# **Thread Safety**
Static members of this type are safe for multi-threaded operations. Instance members of this type are safe for multi-threaded operations. 
# **See Also**
[MProfDp Members](#chmtopic3)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEventDP](#chmtopic28)

[MProfDp.MDPEventDPE](#chmtopic30)

[MProfDp.MDPEventDPCycle](#chmtopic29)

!

<a name="chmbookmark4"></a>Send comments on this topic to <a name="chmbookmark5"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic3"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp Members|
|[MProfDp Class](#chmtopic2)  [Constructors](#chmbookmark6)  [Methods](#chmbookmark7)  [Events](#chmbookmark8)  [See Also](#chmbookmark9)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp](#chmtopic2) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp](#chmtopic4)|Init DP and FDL module. |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Dispose](#chmtopic6)|Overloaded. |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MDPChangeAddress](#chmtopic9)|Change the address of the specified slave. |
|!|[MDPCheckConvFeature](#chmtopic10)|<p>Check for PROFIBUS converter features. </p><p>Features:</p>|
|!|[MDPCloseSlave](#chmtopic11)|Close the cyclic communication with the specified slave. |
|!|[MDPECreateConnection](#chmtopic12)|Create a new connection for DPE MSAC2 operation. MSAC1 connections are automatically created by [MDPOpenSlave(Byte, MProfDp.MDpData, Int32, Int16)](#chmtopic21) if [m_DPV1_Supported](#chmtopic50) = true |
|!|[MDPEDestroyConnection](#chmtopic13)|<p>Destroys connection created with [MDPECreateConnection(Int32)](#chmtopic12). </p><p>Important: If possible, abort the communication over this CRef before closing the connection.</p>|
|!|[MDPEnableDPCycleEvent](#chmtopic14)|Enable receive of event after every PROFIBUS cycle. |
|!|[MDPEnableDPEEvent](#chmtopic15)|Enable receive of DPE events. |
|!|[MDPEnableDPEvent](#chmtopic16)|Enable receive of PROFIBUS DP events. |
|!|[MDPEReadResult](#chmtopic17)|Get Result from the DPE statemachine. This can be either a confirmation to a request or an indication. Call this function after receiveing a [MDPEventDPE](#chmtopic30) event. |
|!|[MDPESendRequest](#chmtopic18)|Send a request to the DPE statemachine. |
|!|[MDPGetCfg](#chmtopic19)|Get the default configuration of the specified slave. |
|!|[MDPIdentifySlave](#chmtopic20)|Get ident number of specified slave. This function could also be used to find Slaves on the bus. |
|!|[MDPOpenSlave](#chmtopic21)|Open the communication with the specified slave. |
|!|[MDPReadResult](#chmtopic22)|Get the result of an DP request. |
|!|[MDPReadSlaveData](#chmtopic23)|Read the cyclic operation data of the given slave. |
|!|[MDPSendPrm](#chmtopic24)|Send extra parameters to the specified slave. |
|!|[MDPSetFDLReceiveTimeout](#chmtopic25)|Set Timeout for FDL communication, default is 1000 ms |
|!|[MDPWriteSlaveData](#chmtopic26)|Write new cyclic output data to the given slave buffer. |
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Events**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[MDPEventDP](#chmtopic28)|Event is generated when an PROFIBUS DP action is finished. Read the DP event with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). |
|!|[MDPEventDPCycle](#chmtopic29)|Event is generated when a PROFIBUS DP cycle is finished and new data is present. |
|!|[MDPEventDPE](#chmtopic30)|Event is generated when a PROFIBUS DPE event occurs. Read the DPE event with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark10"></a>Send comments on this topic to <a name="chmbookmark11"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic4"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp Constructor |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark12)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Init DP and FDL module. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MProfDp(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [String](http://msdn2.microsoft.com/en-us/library/s1wwdcbf)^ *DllName*, </p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [String](http://msdn2.microsoft.com/en-us/library/s1wwdcbf)^ *InitSting*</p><p>)</p>|
#### **Parameters**
*DllName*

Type: [System.String](http://msdn2.microsoft.com/en-us/library/s1wwdcbf)
name of FDL dll NULL=RS232 (fdlrs.dll) (default) Options: "fdlrs": Operation with serial PROFIBUS UART "fdlcp": Operation with SIEMENS Profibus cards. SINEC driver must be installed first. 

*InitSting*

Type: [System.String](http://msdn2.microsoft.com/en-us/library/s1wwdcbf)
Init string for FDL fdlrs: Com port "COMx", NULL=="COM2" (default) fdlcp: Name of PROFIBUS card Entry Point, NULL=="/CP\_L2\_1:/FLC" (default) 
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark13"></a>Send comments on this topic to <a name="chmbookmark14"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic5"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp Methods |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark15)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp](#chmtopic2) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Dispose](#chmtopic6)|Overloaded. |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MDPChangeAddress](#chmtopic9)|Change the address of the specified slave. |
|!|[MDPCheckConvFeature](#chmtopic10)|<p>Check for PROFIBUS converter features. </p><p>Features:</p>|
|!|[MDPCloseSlave](#chmtopic11)|Close the cyclic communication with the specified slave. |
|!|[MDPECreateConnection](#chmtopic12)|Create a new connection for DPE MSAC2 operation. MSAC1 connections are automatically created by [MDPOpenSlave(Byte, MProfDp.MDpData, Int32, Int16)](#chmtopic21) if [m_DPV1_Supported](#chmtopic50) = true |
|!|[MDPEDestroyConnection](#chmtopic13)|<p>Destroys connection created with [MDPECreateConnection(Int32)](#chmtopic12). </p><p>Important: If possible, abort the communication over this CRef before closing the connection.</p>|
|!|[MDPEnableDPCycleEvent](#chmtopic14)|Enable receive of event after every PROFIBUS cycle. |
|!|[MDPEnableDPEEvent](#chmtopic15)|Enable receive of DPE events. |
|!|[MDPEnableDPEvent](#chmtopic16)|Enable receive of PROFIBUS DP events. |
|!|[MDPEReadResult](#chmtopic17)|Get Result from the DPE statemachine. This can be either a confirmation to a request or an indication. Call this function after receiveing a [MDPEventDPE](#chmtopic30) event. |
|!|[MDPESendRequest](#chmtopic18)|Send a request to the DPE statemachine. |
|!|[MDPGetCfg](#chmtopic19)|Get the default configuration of the specified slave. |
|!|[MDPIdentifySlave](#chmtopic20)|Get ident number of specified slave. This function could also be used to find Slaves on the bus. |
|!|[MDPOpenSlave](#chmtopic21)|Open the communication with the specified slave. |
|!|[MDPReadResult](#chmtopic22)|Get the result of an DP request. |
|!|[MDPReadSlaveData](#chmtopic23)|Read the cyclic operation data of the given slave. |
|!|[MDPSendPrm](#chmtopic24)|Send extra parameters to the specified slave. |
|!|[MDPSetFDLReceiveTimeout](#chmtopic25)|Set Timeout for FDL communication, default is 1000 ms |
|!|[MDPWriteSlaveData](#chmtopic26)|Write new cyclic output data to the given slave buffer. |
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark16"></a>Send comments on this topic to <a name="chmbookmark17"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic6"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.Dispose Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark18)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
# **Overload List**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Dispose()](#chmtopic7)|Close DP and FDL module. Destructor is only called by the garbage collector. To close module manually you **must** use [Dispose()](#chmtopic7). |
|!|[Dispose(Boolean)](#chmtopic8)||
# **See Also**
[MProfDp Class](#chmtopic2)

[MProfDp Members](#chmtopic3)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark19"></a>Send comments on this topic to <a name="chmbookmark20"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic7"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.Dispose Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark21)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Close DP and FDL module. Destructor is only called by the garbage collector. To close module manually you **must** use **Dispose()**. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**virtual** **void** Dispose() **sealed**</p>|
#### **Implements[](http://msdn2.microsoft.com/en-us/library/es4s3w1d)**
[IDisposable.Dispose()](http://msdn2.microsoft.com/en-us/library/es4s3w1d)
# **See Also**
[MProfDp Class](#chmtopic2)

[Dispose Overload](#chmtopic6)

[ProfDpClass Namespace](#chmtopic1)

**MProfDp.Dispose()**

!

<a name="chmbookmark22"></a>Send comments on this topic to <a name="chmbookmark23"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic8"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.Dispose Method (Boolean)|
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark24)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**protected**:</p><p>**virtual** **void** Dispose(</p><p>`	`[bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) </p><p>)</p>|
#### **Parameters**
Type: [System.Boolean](http://msdn2.microsoft.com/en-us/library/a28wyd50)
# **See Also**
[MProfDp Class](#chmtopic2)

[Dispose Overload](#chmtopic6)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark25"></a>Send comments on this topic to <a name="chmbookmark26"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic9"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPChangeAddress Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark27)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Change the address of the specified slave. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPChangeAddress(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) *OldAddr*, </p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) *NewAddr*, </p><p>`	`[[OutAttribute](http://msdn2.microsoft.com/en-us/library/k8189tfc)] [short](http://msdn2.microsoft.com/en-us/library/e07e6fds)% *ID*</p><p>)</p>|
#### **Parameters**
*OldAddr*

Type: [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
Current slave address (0..126)

*NewAddr*

Type: [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
New slave address (0..126)

*ID*

Type: [System.Int16](http://msdn2.microsoft.com/en-us/library/e07e6fds) 
Returns acyclic ID of operation
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark28"></a>Send comments on this topic to <a name="chmbookmark29"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic10"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPCheckConvFeature Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark30)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Check for PROFIBUS converter features. 

Features:

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPCheckConvFeature(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) *Feature*</p><p>)</p>|
#### **Parameters**
*Feature*

Type: [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y) 

- 0x01: Feature expensive 
- 0x02: Feature DPV1 
- 0x04: Feature Master 
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark31"></a>Send comments on this topic to <a name="chmbookmark32"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic11"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPCloseSlave Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark33)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Close the cyclic communication with the specified slave. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPCloseSlave(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) *SlvAddr*, </p><p>`	`[[OutAttribute](http://msdn2.microsoft.com/en-us/library/k8189tfc)] [short](http://msdn2.microsoft.com/en-us/library/e07e6fds)% *ID*</p><p>)</p>|
#### **Parameters**
*SlvAddr*

Type: [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
Slave address (0..126)

*ID*

Type: [System.Int16](http://msdn2.microsoft.com/en-us/library/e07e6fds) 
Returns acyclic ID of operation
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark34"></a>Send comments on this topic to <a name="chmbookmark35"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic12"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPECreateConnection Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark36)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Create a new connection for DPE MSAC2 operation. MSAC1 connections are automatically created by [MDPOpenSlave(Byte, MProfDp.MDpData, Int32, Int16)](#chmtopic21) if [m_DPV1_Supported](#chmtopic50) = true 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPECreateConnection(</p><p>`	`[[OutAttribute](http://msdn2.microsoft.com/en-us/library/k8189tfc)] [int](http://msdn2.microsoft.com/en-us/library/td2s409d)% *CRef*</p><p>)</p>|
#### **Parameters**
*CRef*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d) 
Returns reference handle
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPOpenSlave(Byte, MProfDp.MDpData, Int32, Int16)](#chmtopic21)

[MProfDp.MDpData.m_DPV1_Supported](#chmtopic50)

!

<a name="chmbookmark37"></a>Send comments on this topic to <a name="chmbookmark38"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic13"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPEDestroyConnection Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark39)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Destroys connection created with [MDPECreateConnection(Int32)](#chmtopic12). 

Important: If possible, abort the communication over this CRef before closing the connection.

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPEDestroyConnection(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [int](http://msdn2.microsoft.com/en-us/library/td2s409d) *CRef*</p><p>)</p>|
#### **Parameters**
*CRef*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)
Reference handle from [MDPECreateConnection(Int32)](#chmtopic12)
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPECreateConnection(Int32)](#chmtopic12)

!

<a name="chmbookmark40"></a>Send comments on this topic to <a name="chmbookmark41"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic14"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPEnableDPCycleEvent Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark42)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Enable receive of event after every PROFIBUS cycle. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPEnableDPCycleEvent(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) *Enable*</p><p>)</p>|
#### **Parameters**
*Enable*

Type: [System.Boolean](http://msdn2.microsoft.com/en-us/library/a28wyd50)
True=enable PROFIBUS cycle events.
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark43"></a>Send comments on this topic to <a name="chmbookmark44"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic15"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPEnableDPEEvent Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark45)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Enable receive of DPE events. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPEnableDPEEvent(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) *Enable*</p><p>)</p>|
#### **Parameters**
*Enable*

Type: [System.Boolean](http://msdn2.microsoft.com/en-us/library/a28wyd50)
True=enable DPE events.
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark46"></a>Send comments on this topic to <a name="chmbookmark47"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic16"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPEnableDPEvent Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark48)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Enable receive of PROFIBUS DP events. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPEnableDPEvent(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) *Enable*</p><p>)</p>|
#### **Parameters**
*Enable*

Type: [System.Boolean](http://msdn2.microsoft.com/en-us/library/a28wyd50)
True=enable DP events.
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark49"></a>Send comments on this topic to <a name="chmbookmark50"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic17"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPEReadResult Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark51)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Get Result from the DPE statemachine. This can be either a confirmation to a request or an indication. Call this function after receiveing a [MDPEventDPE](#chmtopic30) event. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPEReadResult(</p><p>`	`[MProfDp.MDpeRespBase](#chmtopic132)^% *ppResultInfo*</p><p>)</p>|
#### **Parameters**
*ppResultInfo*

Type: [ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132) 
Return type and information of DPE result.
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEventDPE](#chmtopic30)

!

<a name="chmbookmark52"></a>Send comments on this topic to <a name="chmbookmark53"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic18"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPESendRequest Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark54)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Send a request to the DPE statemachine. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPESendRequest(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [MProfDp.MDpeReqBase](#chmtopic77)^ *pRequestInfo*</p><p>)</p>|
#### **Parameters**
*pRequestInfo*

Type: [ProfDpClass.MProfDp.MDpeReqBase](#chmtopic77)
Type and information for DPE request. A derived class from [MProfDp.MDpeReqBase](#chmtopic77) has to be used. 
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

[ProfDpClass.MProfDp.MDpeReqBase](#chmtopic77)

!

<a name="chmbookmark55"></a>Send comments on this topic to <a name="chmbookmark56"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic19"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPGetCfg Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark57)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Get the default configuration of the specified slave. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPGetCfg(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) *SlvAddr*, </p><p>`	`[[OutAttribute](http://msdn2.microsoft.com/en-us/library/k8189tfc)] [short](http://msdn2.microsoft.com/en-us/library/e07e6fds)% *ID*</p><p>)</p>|
#### **Parameters**
*SlvAddr*

Type: [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
Slave address (0..126)

*ID*

Type: [System.Int16](http://msdn2.microsoft.com/en-us/library/e07e6fds) 
Returns acyclic ID of operation
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark58"></a>Send comments on this topic to <a name="chmbookmark59"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic20"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPIdentifySlave Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark60)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Get ident number of specified slave. This function could also be used to find Slaves on the bus. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPIdentifySlave(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) *SlvAddr*, </p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) *NoRetry*, </p><p>`	`[[OutAttribute](http://msdn2.microsoft.com/en-us/library/k8189tfc)] [short](http://msdn2.microsoft.com/en-us/library/e07e6fds)% *ID*</p><p>)</p>|
#### **Parameters**
*SlvAddr*

Type: [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
Address of slave to get ident number from (0..126)

*NoRetry*

Type: [System.Boolean](http://msdn2.microsoft.com/en-us/library/a28wyd50)
True: No retry on fdl layer (fast!)

*ID*

Type: [System.Int16](http://msdn2.microsoft.com/en-us/library/e07e6fds) 
Returns acyclic ID of operation
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark61"></a>Send comments on this topic to <a name="chmbookmark62"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic21"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPOpenSlave Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark63)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Open the communication with the specified slave. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPOpenSlave(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) *SlvAddr*, </p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [MProfDp.MDpData](#chmtopic43)^ *pDpData*, </p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [int](http://msdn2.microsoft.com/en-us/library/td2s409d) *OpenTimeout*, </p><p>`	`[[OutAttribute](http://msdn2.microsoft.com/en-us/library/k8189tfc)] [short](http://msdn2.microsoft.com/en-us/library/e07e6fds)% *ID*</p><p>)</p>|
#### **Parameters**
*SlvAddr*

Type: [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
Slave address (0..126)

*pDpData*

Type: [ProfDpClass.MProfDp.MDpData](#chmtopic43)
Structure with init data. Look at MDpData with fields to initialize

*OpenTimeout*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)
Timeout in sec. for slave initialisation. If 0 is specified, the result of initialisation is not tested. But if the slave doesn't exist, an [MProfDp.CMProfDpException](#chmtopic31) exception occurs. 

*ID*

Type: [System.Int16](http://msdn2.microsoft.com/en-us/library/e07e6fds) 
Returns acyclic ID of operation
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark64"></a>Send comments on this topic to <a name="chmbookmark65"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic22"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPReadResult Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark66)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Get the result of an DP request. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPReadResult(</p><p>`	`[[OutAttribute](http://msdn2.microsoft.com/en-us/library/k8189tfc)] [MProfDp.MDpResultBase](#chmtopic250)^% *ppResultInfo*</p><p>)</p>|
#### **Parameters**
*ppResultInfo*

Type: [ProfDpClass.MProfDp.MDpResultBase](#chmtopic250) 
Returns class containing DP result information. Look at [MProfDp.MDpResultBase](#chmtopic250) and it's derived classes for more informations. 
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

[ProfDpClass.MProfDp.MDpResultBase](#chmtopic250)

!

<a name="chmbookmark67"></a>Send comments on this topic to <a name="chmbookmark68"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic23"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPReadSlaveData Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark69)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Read the cyclic operation data of the given slave. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPReadSlaveData(</p><p>`	`[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) *SlvAddr*, </p><p>`	`[bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) *bResetDiag*, </p><p>`	`[[OutAttribute](http://msdn2.microsoft.com/en-us/library/k8189tfc)] [MProfDp.MDpData](#chmtopic43)^% *ppDpData*</p><p>)</p>|
#### **Parameters**
*SlvAddr*

Type: [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
Slave address (0..126)

*bResetDiag*

Type: [System.Boolean](http://msdn2.microsoft.com/en-us/library/a28wyd50)
If this value is True, [m_NewDiag](#chmtopic54) will be reset after reading.

*ppDpData*

Type: [ProfDpClass.MProfDp.MDpData](#chmtopic43) 
Result data class. The buffer is held internally and automatically destroyed after MDPCloseSlave
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDpData.m_NewDiag](#chmtopic54)

!

<a name="chmbookmark70"></a>Send comments on this topic to <a name="chmbookmark71"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic24"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPSendPrm Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark72)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Send extra parameters to the specified slave. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPSendPrm(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) *SlvAddr*, </p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] **array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ *NormParameters*, </p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] **array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ *UserParameters*, </p><p>`	`[[OutAttribute](http://msdn2.microsoft.com/en-us/library/k8189tfc)] [short](http://msdn2.microsoft.com/en-us/library/e07e6fds)% *ID*</p><p>)</p>|
#### **Parameters**
*SlvAddr*

Type: [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
Slave address (0..126)

*NormParameters*

Type:  [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y) []
Standard parameters (7 bytes)

*UserParameters*

Type:  [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y) []
User parameters

*ID*

Type: [System.Int16](http://msdn2.microsoft.com/en-us/library/e07e6fds) 
Returns acyclic ID of operation
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark73"></a>Send comments on this topic to <a name="chmbookmark74"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic25"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPSetFDLReceiveTimeout Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark75)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Set Timeout for FDL communication, default is 1000 ms 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPSetFDLReceiveTimeout(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [int](http://msdn2.microsoft.com/en-us/library/td2s409d) *Timeout*</p><p>)</p>|
#### **Parameters**
*Timeout*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)
FDL timeout [ms].
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark76"></a>Send comments on this topic to <a name="chmbookmark77"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic26"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPWriteSlaveData Method |
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark78)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Write new cyclic output data to the given slave buffer. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**void** MDPWriteSlaveData(</p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] [unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) *SlvAddr*, </p><p>`	`[[InAttribute](http://msdn2.microsoft.com/en-us/library/73wbd667)] **array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ *OutputData*</p><p>)</p>|
#### **Parameters**
*SlvAddr*

Type: [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
Slave address (0..126)

*OutputData*

Type:  [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y) []
Cyclic output data, must have the correct length.
# **Exceptions**

|**Exception**|**Condition**|
| :- | :- |
|[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)|Throws CMProfDpException on failure|
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark79"></a>Send comments on this topic to <a name="chmbookmark80"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic27"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp Events|
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark81)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp](#chmtopic2) type exposes the following members.
# **Events**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[MDPEventDP](#chmtopic28)|Event is generated when an PROFIBUS DP action is finished. Read the DP event with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). |
|!|[MDPEventDPCycle](#chmtopic29)|Event is generated when a PROFIBUS DP cycle is finished and new data is present. |
|!|[MDPEventDPE](#chmtopic30)|Event is generated when a PROFIBUS DPE event occurs. Read the DPE event with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). |
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark82"></a>Send comments on this topic to <a name="chmbookmark83"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic28"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPEventDP Event|
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark84)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Event is generated when an PROFIBUS DP action is finished. Read the DP event with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>` `**event** [MProfDp.DDPEventDP](#chmtopic40)^ MDPEventDP {</p><p>`	`**void** **add** ([MProfDp.DDPEventDP](#chmtopic40)^ *value*);</p><p>`	`**void** **remove** ([MProfDp.DDPEventDP](#chmtopic40)^ *value*);</p><p>}</p>|
# **Remarks**
This event is generated by a different thread, so make sure all functions called from this event are thread safe. Use BeginInvoke() in the event callback and not Invoke() to prevent a deadlock! [MProfDp](#chmtopic2) members are thread safe. 
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22)

[ProfDpClass.MProfDp](#chmtopic2)

!

<a name="chmbookmark85"></a>Send comments on this topic to <a name="chmbookmark86"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic29"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPEventDPCycle Event|
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark87)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Event is generated when a PROFIBUS DP cycle is finished and new data is present. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>` `**event** [MProfDp.DDPEventDPCycle](#chmtopic41)^ MDPEventDPCycle {</p><p>`	`**void** **add** ([MProfDp.DDPEventDPCycle](#chmtopic41)^ *value*);</p><p>`	`**void** **remove** ([MProfDp.DDPEventDPCycle](#chmtopic41)^ *value*);</p><p>}</p>|
# **Remarks**
This event is generated by a different thread, so make sure all functions called from this event are thread safe. Use BeginInvoke() in the event callback and not Invoke() to prevent a deadlock! [MProfDp](#chmtopic2) members are thread safe. 
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

[ProfDpClass.MProfDp](#chmtopic2)

!

<a name="chmbookmark88"></a>Send comments on this topic to <a name="chmbookmark89"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic30"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDPEventDPE Event|
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark90)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Event is generated when a PROFIBUS DPE event occurs. Read the DPE event with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>` `**event** [MProfDp.DDPEventDPE](#chmtopic42)^ MDPEventDPE {</p><p>`	`**void** **add** ([MProfDp.DDPEventDPE](#chmtopic42)^ *value*);</p><p>`	`**void** **remove** ([MProfDp.DDPEventDPE](#chmtopic42)^ *value*);</p><p>}</p>|
# **Remarks**
This event is generated by a different thread, so make sure all functions called from this event are thread safe. Use BeginInvoke() in the event callback and not Invoke() to prevent a deadlock! [MProfDp](#chmtopic2) members are thread safe. 
# **See Also**
[MProfDp Class](#chmtopic2)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

[ProfDpClass.MProfDp](#chmtopic2)

!

<a name="chmbookmark91"></a>Send comments on this topic to <a name="chmbookmark92"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic31"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.CMProfDpException Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic32)  [See Also](#chmbookmark93)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Exception class, creates special exceptions for [MProfDp](#chmtopic2). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** CMProfDpException : **public** [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[System.Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59)
`    `**ProfDpClass.MProfDp.CMProfDpException**
# **See Also**
[MProfDp.CMProfDpException Members](#chmtopic32)

[ProfDpClass Namespace](#chmtopic1)

[ProfDpClass.MProfDp.MDpResult](#chmtopic249)

[ProfDpClass.MProfDp](#chmtopic2)

!

<a name="chmbookmark94"></a>Send comments on this topic to <a name="chmbookmark95"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic32"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.CMProfDpException Members|
|[MProfDp.CMProfDpException Class](#chmtopic31)  [Constructors](#chmbookmark96)  [Methods](#chmbookmark97)  [Fields](#chmbookmark98)  [Properties](#chmbookmark99)  [See Also](#chmbookmark100)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.CMProfDpException](#chmtopic31) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.CMProfDpException](#chmtopic33)|Overloaded. |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetBaseException](http://msdn2.microsoft.com/en-us/library/49kcee3b)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetObjectData](http://msdn2.microsoft.com/en-us/library/fwb1489e)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/44zb316t)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/es4y6f7e)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ErrorCode](#chmtopic37)|Type of exception. For possibles values see [MProfDp.MDpResult](#chmtopic249). |
# **Properties**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Data](http://msdn2.microsoft.com/en-us/library/2wyfbc48)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[HelpLink](http://msdn2.microsoft.com/en-us/library/71tawy4s)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[HResult](http://msdn2.microsoft.com/en-us/library/sh5cw61c)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[InnerException](http://msdn2.microsoft.com/en-us/library/902sca80)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[Message](http://msdn2.microsoft.com/en-us/library/9btwf6wk)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[Source](http://msdn2.microsoft.com/en-us/library/85weac5w)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[StackTrace](http://msdn2.microsoft.com/en-us/library/dxzhy005)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[TargetSite](http://msdn2.microsoft.com/en-us/library/2wchw354)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
# **See Also**
[MProfDp.CMProfDpException Class](#chmtopic31)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark101"></a>Send comments on this topic to <a name="chmbookmark102"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic33"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.CMProfDpException Constructor |
|[MProfDp.CMProfDpException Class](#chmtopic31)  [See Also](#chmbookmark103)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
# **Overload List**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.CMProfDpException()](#chmtopic34)|Creates CMProfDpException exception with error code set to MDP\_NO\_ERROR. |
| |[MProfDp.CMProfDpException(Int32)](#chmtopic35)|Creates CMProfDpException exception with specified error code |
# **See Also**
[MProfDp.CMProfDpException Class](#chmtopic31)

[MProfDp.CMProfDpException Members](#chmtopic32)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark104"></a>Send comments on this topic to <a name="chmbookmark105"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic34"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.CMProfDpException Constructor |
|[MProfDp.CMProfDpException Class](#chmtopic31)  [See Also](#chmbookmark106)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Creates CMProfDpException exception with error code set to MDP\_NO\_ERROR. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>CMProfDpException()</p>|
# **See Also**
[MProfDp.CMProfDpException Class](#chmtopic31)

[MProfDp.CMProfDpException Overload](#chmtopic33)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark107"></a>Send comments on this topic to <a name="chmbookmark108"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic35"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.CMProfDpException Constructor (Int32)|
|[MProfDp.CMProfDpException Class](#chmtopic31)  [See Also](#chmbookmark109)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Creates CMProfDpException exception with specified error code 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>CMProfDpException(</p><p>`	`[int](http://msdn2.microsoft.com/en-us/library/td2s409d) *ErrorCode*</p><p>)</p>|
#### **Parameters**
*ErrorCode*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)
Type of exception. For possibles values see [MProfDp.MDpResult](#chmtopic249). 
# **See Also**
[MProfDp.CMProfDpException Class](#chmtopic31)

[MProfDp.CMProfDpException Overload](#chmtopic33)

[ProfDpClass Namespace](#chmtopic1)

[ProfDpClass.MProfDp.MDpResult](#chmtopic249)

[ProfDpClass.MProfDp](#chmtopic2)

!

<a name="chmbookmark110"></a>Send comments on this topic to <a name="chmbookmark111"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic36"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.CMProfDpException Fields|
|[MProfDp.CMProfDpException Class](#chmtopic31)  [See Also](#chmbookmark112)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.CMProfDpException](#chmtopic31) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ErrorCode](#chmtopic37)|Type of exception. For possibles values see [MProfDp.MDpResult](#chmtopic249). |
# **See Also**
[MProfDp.CMProfDpException Class](#chmtopic31)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark113"></a>Send comments on this topic to <a name="chmbookmark114"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic37"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.CMProfDpException.m\_ErrorCode Field|
|[MProfDp.CMProfDpException Class](#chmtopic31)  [See Also](#chmbookmark115)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Type of exception. For possibles values see [MProfDp.MDpResult](#chmtopic249). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[MProfDp.MDpResult](#chmtopic249) m\_ErrorCode</p>|
# **See Also**
[MProfDp.CMProfDpException Class](#chmtopic31)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark116"></a>Send comments on this topic to <a name="chmbookmark117"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic38"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.CMProfDpException Methods |
|[MProfDp.CMProfDpException Class](#chmtopic31)  [See Also](#chmbookmark118)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.CMProfDpException](#chmtopic31) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetBaseException](http://msdn2.microsoft.com/en-us/library/49kcee3b)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetObjectData](http://msdn2.microsoft.com/en-us/library/fwb1489e)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/44zb316t)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/es4y6f7e)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
# **See Also**
[MProfDp.CMProfDpException Class](#chmtopic31)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark119"></a>Send comments on this topic to <a name="chmbookmark120"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic39"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.CMProfDpException Properties |
|[MProfDp.CMProfDpException Class](#chmtopic31)  [See Also](#chmbookmark121)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.CMProfDpException](#chmtopic31) type exposes the following members.
# **Properties**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Data](http://msdn2.microsoft.com/en-us/library/2wyfbc48)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[HelpLink](http://msdn2.microsoft.com/en-us/library/71tawy4s)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[HResult](http://msdn2.microsoft.com/en-us/library/sh5cw61c)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[InnerException](http://msdn2.microsoft.com/en-us/library/902sca80)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[Message](http://msdn2.microsoft.com/en-us/library/9btwf6wk)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[Source](http://msdn2.microsoft.com/en-us/library/85weac5w)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[StackTrace](http://msdn2.microsoft.com/en-us/library/dxzhy005)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
|!|[TargetSite](http://msdn2.microsoft.com/en-us/library/2wchw354)|(Inherited from [Exception](http://msdn2.microsoft.com/en-us/library/c18k6c59).)|
# **See Also**
[MProfDp.CMProfDpException Class](#chmtopic31)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark122"></a>Send comments on this topic to <a name="chmbookmark123"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic40"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.DDPEventDP Delegate|
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark124)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Delegate for [MDPEventDPE](#chmtopic30) event. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **delegate** **void** DDPEventDP()|
# **See Also**
[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark125"></a>Send comments on this topic to <a name="chmbookmark126"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic41"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.DDPEventDPCycle Delegate|
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark127)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Delegate for [MDPEventDPCycle](#chmtopic29) event. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **delegate** **void** DDPEventDPCycle()|
# **See Also**
[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark128"></a>Send comments on this topic to <a name="chmbookmark129"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic42"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.DDPEventDPE Delegate|
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark130)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Delegate for [MDPEventDPE](#chmtopic30) event. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **delegate** **void** DDPEventDPE()|
# **See Also**
[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark131"></a>Send comments on this topic to <a name="chmbookmark132"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic43"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic44)  [See Also](#chmbookmark133)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data class for setting and receiving cyclic PROFIBUS DP information with members [MDPOpenSlave(Byte, MProfDp.MDpData, Int32, Int16)](#chmtopic21), [MDPReadSlaveData(Byte, Boolean, MProfDp.MDpData)](#chmtopic23) and [MDPWriteSlaveData(Byte, Byte\[\])](#chmtopic26). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpData|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `**ProfDpClass.MProfDp.MDpData**
# **See Also**
[MProfDp.MDpData Members](#chmtopic44)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPOpenSlave(Byte, MProfDp.MDpData, Int32, Int16)](#chmtopic21)

[MProfDp.MDPReadSlaveData(Byte, Boolean, MProfDp.MDpData)](#chmtopic23)

[MProfDp.MDPWriteSlaveData(Byte, Byte\[\])](#chmtopic26)

!

<a name="chmbookmark134"></a>Send comments on this topic to <a name="chmbookmark135"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic44"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData Members|
|[MProfDp.MDpData Class](#chmtopic43)  [Constructors](#chmbookmark136)  [Methods](#chmbookmark137)  [Fields](#chmbookmark138)  [See Also](#chmbookmark139)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpData](#chmtopic43) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpData](#chmtopic45)|Dummy constructor. Class is only data storage. |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_C1_Response_Timeout](#chmtopic47)|Set on startup: CLASS1 Response Timeout [10ms] |
|!|[m_Communicate](#chmtopic48)|Receive: true = slave is communicating |
|!|[m_Configuration](#chmtopic49)|Set on startup: configuration, size 256 bytes |
|!|[m_DPV1_Supported](#chmtopic50)|Set on startup: enable DPV1 support. A CRef identical to the slave address is created for the MSAC1 connection |
|!|[m_Extra_Alarm_SAP](#chmtopic51)|Set on startup: Extra DPV1 Alarm SAP |
|!|[m_InputData](#chmtopic52)|Receive: input data |
|!|[m_Max_Channel_Data_Length](#chmtopic53)|Set on startup: max DPV1 channel length (4..244) |
|!|[m_NewDiag](#chmtopic54)|Receive: true = new diag data present, automatically cleared by [MDPReadSlaveData(Byte, Boolean, MProfDp.MDpData)](#chmtopic23) if specified. |
|!|[m_NormDiagnosis](#chmtopic55)|Receive: norm diagnosis |
|!|[m_NormParameters](#chmtopic56)|Set on startup: norm parameter. Ident number is read from slave, size 7 bytes |
|!|[m_Operate](#chmtopic57)|Receive: true = slave is in state operate |
|!|[m_OutputData](#chmtopic58)|Set on startup and with DPWriteSlaveData(): output data to send, size 256 bytes |
|!|[m_UserDiagnosis](#chmtopic59)|Receive: user diagnosis |
|!|[m_UserParameters](#chmtopic60)|Set on startup: user parameter, size 248 bytes |
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark140"></a>Send comments on this topic to <a name="chmbookmark141"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic45"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData Constructor |
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark142)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Dummy constructor. Class is only data storage. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpData()</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark143"></a>Send comments on this topic to <a name="chmbookmark144"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic46"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData Fields|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark145)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpData](#chmtopic43) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_C1_Response_Timeout](#chmtopic47)|Set on startup: CLASS1 Response Timeout [10ms] |
|!|[m_Communicate](#chmtopic48)|Receive: true = slave is communicating |
|!|[m_Configuration](#chmtopic49)|Set on startup: configuration, size 256 bytes |
|!|[m_DPV1_Supported](#chmtopic50)|Set on startup: enable DPV1 support. A CRef identical to the slave address is created for the MSAC1 connection |
|!|[m_Extra_Alarm_SAP](#chmtopic51)|Set on startup: Extra DPV1 Alarm SAP |
|!|[m_InputData](#chmtopic52)|Receive: input data |
|!|[m_Max_Channel_Data_Length](#chmtopic53)|Set on startup: max DPV1 channel length (4..244) |
|!|[m_NewDiag](#chmtopic54)|Receive: true = new diag data present, automatically cleared by [MDPReadSlaveData(Byte, Boolean, MProfDp.MDpData)](#chmtopic23) if specified. |
|!|[m_NormDiagnosis](#chmtopic55)|Receive: norm diagnosis |
|!|[m_NormParameters](#chmtopic56)|Set on startup: norm parameter. Ident number is read from slave, size 7 bytes |
|!|[m_Operate](#chmtopic57)|Receive: true = slave is in state operate |
|!|[m_OutputData](#chmtopic58)|Set on startup and with DPWriteSlaveData(): output data to send, size 256 bytes |
|!|[m_UserDiagnosis](#chmtopic59)|Receive: user diagnosis |
|!|[m_UserParameters](#chmtopic60)|Set on startup: user parameter, size 248 bytes |
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark146"></a>Send comments on this topic to <a name="chmbookmark147"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic47"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_C1\_Response\_Timeout Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark148)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Set on startup: CLASS1 Response Timeout [10ms] 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[int](http://msdn2.microsoft.com/en-us/library/td2s409d) m\_C1\_Response\_Timeout</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark149"></a>Send comments on this topic to <a name="chmbookmark150"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic48"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_Communicate Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark151)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Receive: true = slave is communicating 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) m\_Communicate</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark152"></a>Send comments on this topic to <a name="chmbookmark153"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic49"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_Configuration Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark154)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Set on startup: configuration, size 256 bytes 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_Configuration</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark155"></a>Send comments on this topic to <a name="chmbookmark156"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic50"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_DPV1\_Supported Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark157)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Set on startup: enable DPV1 support. A CRef identical to the slave address is created for the MSAC1 connection 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) m\_DPV1\_Supported</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark158"></a>Send comments on this topic to <a name="chmbookmark159"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic51"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_Extra\_Alarm\_SAP Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark160)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Set on startup: Extra DPV1 Alarm SAP 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) m\_Extra\_Alarm\_SAP</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark161"></a>Send comments on this topic to <a name="chmbookmark162"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic52"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_InputData Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark163)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Receive: input data 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_InputData</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark164"></a>Send comments on this topic to <a name="chmbookmark165"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic53"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_Max\_Channel\_Data\_Length Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark166)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Set on startup: max DPV1 channel length (4..244) 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_Max\_Channel\_Data\_Length</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark167"></a>Send comments on this topic to <a name="chmbookmark168"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic54"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_NewDiag Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark169)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Receive: true = new diag data present, automatically cleared by [MDPReadSlaveData(Byte, Boolean, MProfDp.MDpData)](#chmtopic23) if specified. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) m\_NewDiag</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPReadSlaveData(Byte, Boolean, MProfDp.MDpData)](#chmtopic23)

!

<a name="chmbookmark170"></a>Send comments on this topic to <a name="chmbookmark171"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic55"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_NormDiagnosis Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark172)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Receive: norm diagnosis 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_NormDiagnosis</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark173"></a>Send comments on this topic to <a name="chmbookmark174"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic56"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_NormParameters Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark175)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Set on startup: norm parameter. Ident number is read from slave, size 7 bytes 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_NormParameters</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark176"></a>Send comments on this topic to <a name="chmbookmark177"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic57"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_Operate Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark178)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Receive: true = slave is in state operate 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) m\_Operate</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark179"></a>Send comments on this topic to <a name="chmbookmark180"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic58"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_OutputData Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark181)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Set on startup and with DPWriteSlaveData(): output data to send, size 256 bytes 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_OutputData</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark182"></a>Send comments on this topic to <a name="chmbookmark183"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic59"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_UserDiagnosis Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark184)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Receive: user diagnosis 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_UserDiagnosis</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark185"></a>Send comments on this topic to <a name="chmbookmark186"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic60"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData.m\_UserParameters Field|
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark187)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Set on startup: user parameter, size 248 bytes 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_UserParameters</p>|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark188"></a>Send comments on this topic to <a name="chmbookmark189"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic61"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpData Methods |
|[MProfDp.MDpData Class](#chmtopic43)  [See Also](#chmbookmark190)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpData](#chmtopic43) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpData Class](#chmtopic43)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark191"></a>Send comments on this topic to <a name="chmbookmark192"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic62"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic63)  [See Also](#chmbookmark193)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
DPE definition of the additional address parameter structure 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeAddAddrParam|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `**ProfDpClass.MProfDp.MDpeAddAddrParam**
# **See Also**
[MProfDp.MDpeAddAddrParam Members](#chmtopic63)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark194"></a>Send comments on this topic to <a name="chmbookmark195"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic63"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam Members|
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [Constructors](#chmbookmark196)  [Methods](#chmbookmark197)  [Fields](#chmbookmark198)  [See Also](#chmbookmark199)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeAddAddrParam](#chmtopic62) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeAddAddrParam](#chmtopic64)|Dummy constructor. Class is only data storage. |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_DAPI](#chmtopic66)|Destination API |
|!|[m_DMACAddr](#chmtopic67)|Destination MAC address |
|!|[m_DNetAddr](#chmtopic68)|Destination Network address (6 bytes) |
|!|[m_DSCL](#chmtopic69)|Destination SCL |
|!|[m_SAPI](#chmtopic70)|Source API |
|!|[m_SMACAddr](#chmtopic71)|Source MAC address |
|!|[m_SNetAddr](#chmtopic72)|Source Network address (6 bytes) |
|!|[m_SSCL](#chmtopic73)|Source SCL |
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark200"></a>Send comments on this topic to <a name="chmbookmark201"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic64"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam Constructor |
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [See Also](#chmbookmark202)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Dummy constructor. Class is only data storage. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeAddAddrParam()</p>|
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark203"></a>Send comments on this topic to <a name="chmbookmark204"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic65"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam Fields|
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [See Also](#chmbookmark205)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeAddAddrParam](#chmtopic62) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_DAPI](#chmtopic66)|Destination API |
|!|[m_DMACAddr](#chmtopic67)|Destination MAC address |
|!|[m_DNetAddr](#chmtopic68)|Destination Network address (6 bytes) |
|!|[m_DSCL](#chmtopic69)|Destination SCL |
|!|[m_SAPI](#chmtopic70)|Source API |
|!|[m_SMACAddr](#chmtopic71)|Source MAC address |
|!|[m_SNetAddr](#chmtopic72)|Source Network address (6 bytes) |
|!|[m_SSCL](#chmtopic73)|Source SCL |
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark206"></a>Send comments on this topic to <a name="chmbookmark207"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic66"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam.m\_DAPI Field|
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [See Also](#chmbookmark208)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Destination API 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_DAPI</p>|
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark209"></a>Send comments on this topic to <a name="chmbookmark210"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic67"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam.m\_DMACAddr Field|
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [See Also](#chmbookmark211)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Destination MAC address 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_DMACAddr</p>|
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark212"></a>Send comments on this topic to <a name="chmbookmark213"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic68"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam.m\_DNetAddr Field|
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [See Also](#chmbookmark214)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Destination Network address (6 bytes) 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_DNetAddr</p>|
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark215"></a>Send comments on this topic to <a name="chmbookmark216"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic69"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam.m\_DSCL Field|
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [See Also](#chmbookmark217)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Destination SCL 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_DSCL</p>|
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark218"></a>Send comments on this topic to <a name="chmbookmark219"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic70"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam.m\_SAPI Field|
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [See Also](#chmbookmark220)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Source API 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_SAPI</p>|
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark221"></a>Send comments on this topic to <a name="chmbookmark222"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic71"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam.m\_SMACAddr Field|
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [See Also](#chmbookmark223)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Source MAC address 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_SMACAddr</p>|
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark224"></a>Send comments on this topic to <a name="chmbookmark225"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic72"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam.m\_SNetAddr Field|
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [See Also](#chmbookmark226)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Source Network address (6 bytes) 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_SNetAddr</p>|
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark227"></a>Send comments on this topic to <a name="chmbookmark228"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic73"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam.m\_SSCL Field|
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [See Also](#chmbookmark229)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Source SCL 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_SSCL</p>|
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark230"></a>Send comments on this topic to <a name="chmbookmark231"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic74"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeAddAddrParam Methods |
|[MProfDp.MDpeAddAddrParam Class](#chmtopic62)  [See Also](#chmbookmark232)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeAddAddrParam](#chmtopic62) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeAddAddrParam Class](#chmtopic62)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark233"></a>Send comments on this topic to <a name="chmbookmark234"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic75"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeFaultCodes Enumeration|
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark235)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
DPE codes for fault reasons (MSAC1) in [MProfDp.MDpeRespMASC1IndiFault](#chmtopic146) Class. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **enum class** MDpeFaultCodes|
# **Members**

||**Member name**|**Description**|
| :- | :- | :- |
||**MDPE\_MSAC1\_FAULT**|MSAC1 processing fault |
||**MDPE\_DDLM\_FDL\_FAULT**|FDL fault |
# **See Also**
[ProfDpClass Namespace](#chmtopic1)

[ProfDpClass.MProfDp.MDpeRespMASC1IndiFault](#chmtopic146)

!

<a name="chmbookmark236"></a>Send comments on this topic to <a name="chmbookmark237"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic76"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRejectCodes Enumeration|
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark238)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
DPE codes for reject reasons in [MProfDp.MDpeRespMSAC2IndiReject](#chmtopic221) and [MProfDp.MDpeRespMASC1IndiReject](#chmtopic152) Classes. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **enum class** MDpeRejectCodes|
# **Members**

||**Member name**|**Description**|
| :- | :- | :- |
||**MDPE\_REJ\_IV**|MSAC1 invalid service reject |
||**MDPE\_REJ\_ABORT**|MSAC1 abort reject |
||**MDPE\_REJ\_SE**|MSAC1 service reject |
||**MDPE\_REJ\_PS**|Number of parallel service requests exceeded |
||**MDPE\_REJ\_LE**|Max\_data\_len\_unit overflow |
# **See Also**
[ProfDpClass Namespace](#chmtopic1)

[ProfDpClass.MProfDp.MDpeRespMSAC2IndiReject](#chmtopic221)

[ProfDpClass.MProfDp.MDpeRespMASC1IndiReject](#chmtopic152)

!

<a name="chmbookmark239"></a>Send comments on this topic to <a name="chmbookmark240"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic77"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqBase Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic78)  [See Also](#chmbookmark241)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Definition of the request data (base class) in [MDPESendRequest(MProfDp.MDpeReqBase)](#chmtopic18). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeReqBase|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `**ProfDpClass.MProfDp.MDpeReqBase**
`    `[ProfDpClass.MProfDp.MDpeReqMASC2Abort](#chmtopic83)
`    `[ProfDpClass.MProfDp.MDpeReqMASC2Init](#chmtopic90)
`    `[ProfDpClass.MProfDp.MDpeReqMASC2Reset](#chmtopic103)
`    `[ProfDpClass.MProfDp.MDpeReqMASC2Transport](#chmtopic108)
`    `[ProfDpClass.MProfDp.MDpeReqMASCXRead](#chmtopic116)
`    `[ProfDpClass.MProfDp.MDpeReqMASCXWrite](#chmtopic124)
# **See Also**
[MProfDp.MDpeReqBase Members](#chmtopic78)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPESendRequest(MProfDp.MDpeReqBase)](#chmtopic18)

!

<a name="chmbookmark242"></a>Send comments on this topic to <a name="chmbookmark243"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic78"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqBase Members|
|[MProfDp.MDpeReqBase Class](#chmtopic77)  [Constructors](#chmbookmark244)  [Methods](#chmbookmark245)  [Fields](#chmbookmark246)  [See Also](#chmbookmark247)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeReqBase](#chmtopic77) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeReqBase](#chmtopic79)|Protected constructor, only create derived classes. |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). |
# **See Also**
[MProfDp.MDpeReqBase Class](#chmtopic77)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark248"></a>Send comments on this topic to <a name="chmbookmark249"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic79"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqBase Constructor |
|[MProfDp.MDpeReqBase Class](#chmtopic77)  [See Also](#chmbookmark250)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Protected constructor, only create derived classes. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**protected**:</p><p>MDpeReqBase()</p>|
# **See Also**
[MProfDp.MDpeReqBase Class](#chmtopic77)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark251"></a>Send comments on this topic to <a name="chmbookmark252"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic80"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqBase Fields|
|[MProfDp.MDpeReqBase Class](#chmtopic77)  [See Also](#chmbookmark253)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqBase](#chmtopic77) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). |
# **See Also**
[MProfDp.MDpeReqBase Class](#chmtopic77)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark254"></a>Send comments on this topic to <a name="chmbookmark255"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic81"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqBase.m\_CRef Field|
|[MProfDp.MDpeReqBase Class](#chmtopic77)  [See Also](#chmbookmark256)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[int](http://msdn2.microsoft.com/en-us/library/td2s409d) m\_CRef</p>|
# **See Also**
[MProfDp.MDpeReqBase Class](#chmtopic77)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPECreateConnection(Int32)](#chmtopic12)

!

<a name="chmbookmark257"></a>Send comments on this topic to <a name="chmbookmark258"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic82"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqBase Methods |
|[MProfDp.MDpeReqBase Class](#chmtopic77)  [See Also](#chmbookmark259)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqBase](#chmtopic77) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeReqBase Class](#chmtopic77)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark260"></a>Send comments on this topic to <a name="chmbookmark261"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic83"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Abort Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic84)  [See Also](#chmbookmark262)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE abort request 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeReqMASC2Abort : **public** [MProfDp.MDpeReqBase](#chmtopic77)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeReqBase](#chmtopic77)
`    `**ProfDpClass.MProfDp.MDpeReqMASC2Abort**
# **See Also**
[MProfDp.MDpeReqMASC2Abort Members](#chmtopic84)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark263"></a>Send comments on this topic to <a name="chmbookmark264"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic84"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Abort Members|
|[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)  [Constructors](#chmbookmark265)  [Methods](#chmbookmark266)  [Fields](#chmbookmark267)  [See Also](#chmbookmark268)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeReqMASC2Abort](#chmtopic83) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeReqMASC2Abort](#chmtopic85)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
|!|[m_Reason](#chmtopic87)|Reason code |
|!|[m_Subnet](#chmtopic88)|Subnet |
# **See Also**
[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark269"></a>Send comments on this topic to <a name="chmbookmark270"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic85"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Abort Constructor |
|[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)  [See Also](#chmbookmark271)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeReqMASC2Abort()</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark272"></a>Send comments on this topic to <a name="chmbookmark273"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic86"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Abort Fields|
|[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)  [See Also](#chmbookmark274)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASC2Abort](#chmtopic83) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
|!|[m_Reason](#chmtopic87)|Reason code |
|!|[m_Subnet](#chmtopic88)|Subnet |
# **See Also**
[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark275"></a>Send comments on this topic to <a name="chmbookmark276"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic87"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Abort.m\_Reason Field|
|[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)  [See Also](#chmbookmark277)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Reason code 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_Reason</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark278"></a>Send comments on this topic to <a name="chmbookmark279"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic88"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Abort.m\_Subnet Field|
|[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)  [See Also](#chmbookmark280)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Subnet 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_Subnet</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark281"></a>Send comments on this topic to <a name="chmbookmark282"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic89"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Abort Methods |
|[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)  [See Also](#chmbookmark283)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASC2Abort](#chmtopic83) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeReqMASC2Abort Class](#chmtopic83)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark284"></a>Send comments on this topic to <a name="chmbookmark285"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic90"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic91)  [See Also](#chmbookmark286)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DEP init request 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeReqMASC2Init : **public** [MProfDp.MDpeReqBase](#chmtopic77)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeReqBase](#chmtopic77)
`    `**ProfDpClass.MProfDp.MDpeReqMASC2Init**
# **See Also**
[MProfDp.MDpeReqMASC2Init Members](#chmtopic91)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark287"></a>Send comments on this topic to <a name="chmbookmark288"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic91"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init Members|
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [Constructors](#chmbookmark289)  [Methods](#chmbookmark290)  [Fields](#chmbookmark291)  [See Also](#chmbookmark292)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeReqMASC2Init](#chmtopic90) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeReqMASC2Init](#chmtopic92)|Public constructor, initializes [m_AddAddrParam](#chmtopic94). |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_AddAddrParam](#chmtopic94)|Add addr param |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
|!|[m_FeaturesSupported1](#chmtopic95)|Features supported 1 |
|!|[m_FeaturesSupported2](#chmtopic96)|Features supported 2 |
|!|[m_ProfileFeaturesSupported1](#chmtopic97)|Profile features supported 1 |
|!|[m_ProfileFeaturesSupported2](#chmtopic98)|Profile features supported 2 |
|!|[m_ProfileIdentNumber](#chmtopic99)|Profile ident number |
|!|[m_RemAdd](#chmtopic100)|Remote address |
|!|[m_SendTimeout](#chmtopic101)|Send timeout [10ms] |
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark293"></a>Send comments on this topic to <a name="chmbookmark294"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic92"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init Constructor |
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [See Also](#chmbookmark295)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor, initializes [m_AddAddrParam](#chmtopic94). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeReqMASC2Init()</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDpeReqMASC2Init.m_AddAddrParam](#chmtopic94)

!

<a name="chmbookmark296"></a>Send comments on this topic to <a name="chmbookmark297"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic93"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init Fields|
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [See Also](#chmbookmark298)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASC2Init](#chmtopic90) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_AddAddrParam](#chmtopic94)|Add addr param |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
|!|[m_FeaturesSupported1](#chmtopic95)|Features supported 1 |
|!|[m_FeaturesSupported2](#chmtopic96)|Features supported 2 |
|!|[m_ProfileFeaturesSupported1](#chmtopic97)|Profile features supported 1 |
|!|[m_ProfileFeaturesSupported2](#chmtopic98)|Profile features supported 2 |
|!|[m_ProfileIdentNumber](#chmtopic99)|Profile ident number |
|!|[m_RemAdd](#chmtopic100)|Remote address |
|!|[m_SendTimeout](#chmtopic101)|Send timeout [10ms] |
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark299"></a>Send comments on this topic to <a name="chmbookmark300"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic94"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init.m\_AddAddrParam Field|
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [See Also](#chmbookmark301)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Add addr param 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[MProfDp.MDpeAddAddrParam](#chmtopic62)^ m\_AddAddrParam</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark302"></a>Send comments on this topic to <a name="chmbookmark303"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic95"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init.m\_FeaturesSupported1 Field|
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [See Also](#chmbookmark304)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Features supported 1 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_FeaturesSupported1</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark305"></a>Send comments on this topic to <a name="chmbookmark306"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic96"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init.m\_FeaturesSupported2 Field|
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [See Also](#chmbookmark307)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Features supported 2 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_FeaturesSupported2</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark308"></a>Send comments on this topic to <a name="chmbookmark309"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic97"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init.m\_ProfileFeaturesSupported1 Field|
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [See Also](#chmbookmark310)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Profile features supported 1 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_ProfileFeaturesSupported1</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark311"></a>Send comments on this topic to <a name="chmbookmark312"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic98"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init.m\_ProfileFeaturesSupported2 Field|
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [See Also](#chmbookmark313)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Profile features supported 2 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_ProfileFeaturesSupported2</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark314"></a>Send comments on this topic to <a name="chmbookmark315"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic99"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init.m\_ProfileIdentNumber Field|
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [See Also](#chmbookmark316)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Profile ident number 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[int](http://msdn2.microsoft.com/en-us/library/td2s409d) m\_ProfileIdentNumber</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark317"></a>Send comments on this topic to <a name="chmbookmark318"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic100"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init.m\_RemAdd Field|
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [See Also](#chmbookmark319)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Remote address 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_RemAdd</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark320"></a>Send comments on this topic to <a name="chmbookmark321"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic101"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init.m\_SendTimeout Field|
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [See Also](#chmbookmark322)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Send timeout [10ms] 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[int](http://msdn2.microsoft.com/en-us/library/td2s409d) m\_SendTimeout</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark323"></a>Send comments on this topic to <a name="chmbookmark324"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic102"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Init Methods |
|[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)  [See Also](#chmbookmark325)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASC2Init](#chmtopic90) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeReqMASC2Init Class](#chmtopic90)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark326"></a>Send comments on this topic to <a name="chmbookmark327"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic103"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Reset Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic104)  [See Also](#chmbookmark328)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE reset request 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeReqMASC2Reset : **public** [MProfDp.MDpeReqBase](#chmtopic77)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeReqBase](#chmtopic77)
`    `**ProfDpClass.MProfDp.MDpeReqMASC2Reset**
# **See Also**
[MProfDp.MDpeReqMASC2Reset Members](#chmtopic104)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark329"></a>Send comments on this topic to <a name="chmbookmark330"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic104"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Reset Members|
|[MProfDp.MDpeReqMASC2Reset Class](#chmtopic103)  [Constructors](#chmbookmark331)  [Methods](#chmbookmark332)  [Fields](#chmbookmark333)  [See Also](#chmbookmark334)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeReqMASC2Reset](#chmtopic103) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeReqMASC2Reset](#chmtopic105)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Reset Class](#chmtopic103)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark335"></a>Send comments on this topic to <a name="chmbookmark336"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic105"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Reset Constructor |
|[MProfDp.MDpeReqMASC2Reset Class](#chmtopic103)  [See Also](#chmbookmark337)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeReqMASC2Reset()</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Reset Class](#chmtopic103)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark338"></a>Send comments on this topic to <a name="chmbookmark339"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic106"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Reset Fields|
|[MProfDp.MDpeReqMASC2Reset Class](#chmtopic103)  [See Also](#chmbookmark340)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASC2Reset](#chmtopic103) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Reset Class](#chmtopic103)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark341"></a>Send comments on this topic to <a name="chmbookmark342"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic107"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Reset Methods |
|[MProfDp.MDpeReqMASC2Reset Class](#chmtopic103)  [See Also](#chmbookmark343)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASC2Reset](#chmtopic103) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeReqMASC2Reset Class](#chmtopic103)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark344"></a>Send comments on this topic to <a name="chmbookmark345"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic108"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Transport Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic109)  [See Also](#chmbookmark346)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE data transport request 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeReqMASC2Transport : **public** [MProfDp.MDpeReqBase](#chmtopic77)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeReqBase](#chmtopic77)
`    `**ProfDpClass.MProfDp.MDpeReqMASC2Transport**
# **See Also**
[MProfDp.MDpeReqMASC2Transport Members](#chmtopic109)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark347"></a>Send comments on this topic to <a name="chmbookmark348"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic109"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Transport Members|
|[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)  [Constructors](#chmbookmark349)  [Methods](#chmbookmark350)  [Fields](#chmbookmark351)  [See Also](#chmbookmark352)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeReqMASC2Transport](#chmtopic108) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeReqMASC2Transport](#chmtopic110)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
|!|[m_Index](#chmtopic112)|Index of data block |
|!|[m_PduData](#chmtopic113)|Write data |
|!|[m_SlotNum](#chmtopic114)|Slot number |
# **See Also**
[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark353"></a>Send comments on this topic to <a name="chmbookmark354"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic110"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Transport Constructor |
|[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)  [See Also](#chmbookmark355)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeReqMASC2Transport()</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark356"></a>Send comments on this topic to <a name="chmbookmark357"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic111"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Transport Fields|
|[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)  [See Also](#chmbookmark358)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASC2Transport](#chmtopic108) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
|!|[m_Index](#chmtopic112)|Index of data block |
|!|[m_PduData](#chmtopic113)|Write data |
|!|[m_SlotNum](#chmtopic114)|Slot number |
# **See Also**
[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark359"></a>Send comments on this topic to <a name="chmbookmark360"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic112"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Transport.m\_Index Field|
|[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)  [See Also](#chmbookmark361)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Index of data block 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_Index</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark362"></a>Send comments on this topic to <a name="chmbookmark363"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic113"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Transport.m\_PduData Field|
|[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)  [See Also](#chmbookmark364)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Write data 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_PduData</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark365"></a>Send comments on this topic to <a name="chmbookmark366"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic114"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Transport.m\_SlotNum Field|
|[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)  [See Also](#chmbookmark367)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Slot number 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_SlotNum</p>|
# **See Also**
[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark368"></a>Send comments on this topic to <a name="chmbookmark369"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic115"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASC2Transport Methods |
|[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)  [See Also](#chmbookmark370)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASC2Transport](#chmtopic108) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeReqMASC2Transport Class](#chmtopic108)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark371"></a>Send comments on this topic to <a name="chmbookmark372"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic116"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXRead Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic117)  [See Also](#chmbookmark373)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE read request 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeReqMASCXRead : **public** [MProfDp.MDpeReqBase](#chmtopic77)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeReqBase](#chmtopic77)
`    `**ProfDpClass.MProfDp.MDpeReqMASCXRead**
# **See Also**
[MProfDp.MDpeReqMASCXRead Members](#chmtopic117)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark374"></a>Send comments on this topic to <a name="chmbookmark375"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic117"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXRead Members|
|[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)  [Constructors](#chmbookmark376)  [Methods](#chmbookmark377)  [Fields](#chmbookmark378)  [See Also](#chmbookmark379)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeReqMASCXRead](#chmtopic116) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeReqMASCXRead](#chmtopic118)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
|!|[m_Index](#chmtopic120)|Index of data block |
|!|[m_Length](#chmtopic121)|Read length |
|!|[m_SlotNum](#chmtopic122)|Slot number |
# **See Also**
[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark380"></a>Send comments on this topic to <a name="chmbookmark381"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic118"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXRead Constructor |
|[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)  [See Also](#chmbookmark382)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeReqMASCXRead()</p>|
# **See Also**
[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark383"></a>Send comments on this topic to <a name="chmbookmark384"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic119"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXRead Fields|
|[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)  [See Also](#chmbookmark385)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASCXRead](#chmtopic116) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
|!|[m_Index](#chmtopic120)|Index of data block |
|!|[m_Length](#chmtopic121)|Read length |
|!|[m_SlotNum](#chmtopic122)|Slot number |
# **See Also**
[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark386"></a>Send comments on this topic to <a name="chmbookmark387"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic120"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXRead.m\_Index Field|
|[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)  [See Also](#chmbookmark388)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Index of data block 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_Index</p>|
# **See Also**
[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark389"></a>Send comments on this topic to <a name="chmbookmark390"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic121"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXRead.m\_Length Field|
|[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)  [See Also](#chmbookmark391)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Read length 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_Length</p>|
# **See Also**
[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark392"></a>Send comments on this topic to <a name="chmbookmark393"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic122"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXRead.m\_SlotNum Field|
|[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)  [See Also](#chmbookmark394)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Slot number 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_SlotNum</p>|
# **See Also**
[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark395"></a>Send comments on this topic to <a name="chmbookmark396"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic123"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXRead Methods |
|[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)  [See Also](#chmbookmark397)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASCXRead](#chmtopic116) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeReqMASCXRead Class](#chmtopic116)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark398"></a>Send comments on this topic to <a name="chmbookmark399"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic124"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXWrite Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic125)  [See Also](#chmbookmark400)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE write request 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeReqMASCXWrite : **public** [MProfDp.MDpeReqBase](#chmtopic77)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeReqBase](#chmtopic77)
`    `**ProfDpClass.MProfDp.MDpeReqMASCXWrite**
# **See Also**
[MProfDp.MDpeReqMASCXWrite Members](#chmtopic125)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark401"></a>Send comments on this topic to <a name="chmbookmark402"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic125"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXWrite Members|
|[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)  [Constructors](#chmbookmark403)  [Methods](#chmbookmark404)  [Fields](#chmbookmark405)  [See Also](#chmbookmark406)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeReqMASCXWrite](#chmtopic124) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeReqMASCXWrite](#chmtopic126)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
|!|[m_Index](#chmtopic128)|Index of data block |
|!|[m_PduData](#chmtopic129)|Write data |
|!|[m_SlotNum](#chmtopic130)|Slot number |
# **See Also**
[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark407"></a>Send comments on this topic to <a name="chmbookmark408"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic126"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXWrite Constructor |
|[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)  [See Also](#chmbookmark409)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeReqMASCXWrite()</p>|
# **See Also**
[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark410"></a>Send comments on this topic to <a name="chmbookmark411"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic127"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXWrite Fields|
|[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)  [See Also](#chmbookmark412)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASCXWrite](#chmtopic124) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic81)|<p>Reference handle. For MSAC1 connections use the slave address, for MSAC2 connections the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeReqBase](#chmtopic77).)</p>|
|!|[m_Index](#chmtopic128)|Index of data block |
|!|[m_PduData](#chmtopic129)|Write data |
|!|[m_SlotNum](#chmtopic130)|Slot number |
# **See Also**
[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark413"></a>Send comments on this topic to <a name="chmbookmark414"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic128"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXWrite.m\_Index Field|
|[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)  [See Also](#chmbookmark415)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Index of data block 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_Index</p>|
# **See Also**
[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark416"></a>Send comments on this topic to <a name="chmbookmark417"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic129"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXWrite.m\_PduData Field|
|[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)  [See Also](#chmbookmark418)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Write data 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_PduData</p>|
# **See Also**
[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark419"></a>Send comments on this topic to <a name="chmbookmark420"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic130"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXWrite.m\_SlotNum Field|
|[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)  [See Also](#chmbookmark421)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Slot number 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_SlotNum</p>|
# **See Also**
[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark422"></a>Send comments on this topic to <a name="chmbookmark423"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic131"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeReqMASCXWrite Methods |
|[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)  [See Also](#chmbookmark424)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeReqMASCXWrite](#chmtopic124) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeReqMASCXWrite Class](#chmtopic124)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark425"></a>Send comments on this topic to <a name="chmbookmark426"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic132"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespBase Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic133)  [See Also](#chmbookmark427)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Definition of the response data (base class) received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespBase|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `**ProfDpClass.MProfDp.MDpeRespBase**
`    `[ProfDpClass.MProfDp.MDpeRespConfNegBase](#chmtopic138)
`    `[ProfDpClass.MProfDp.MDpeRespMASC1IndiFault](#chmtopic146)
`    `[ProfDpClass.MProfDp.MDpeRespMASC1IndiReject](#chmtopic152)
`    `[ProfDpClass.MProfDp.MDpeRespMASC1IndiStarted](#chmtopic158)
`    `[ProfDpClass.MProfDp.MDpeRespMASC1IndiStopped](#chmtopic163)
`    `[ProfDpClass.MProfDp.MDpeRespMSAC2ConfInitPos](#chmtopic173)
`    `[ProfDpClass.MProfDp.MDpeRespMSAC2ConfReset](#chmtopic186)
`    `[ProfDpClass.MProfDp.MDpeRespMSAC2ConfTransPos](#chmtopic196)
`    `[ProfDpClass.MProfDp.MDpeRespMSAC2IndiAbort](#chmtopic202)
`    `[ProfDpClass.MProfDp.MDpeRespMSAC2IndiClosed](#chmtopic211)
`    `[ProfDpClass.MProfDp.MDpeRespMSAC2IndiFault](#chmtopic216)
`    `[ProfDpClass.MProfDp.MDpeRespMSAC2IndiReject](#chmtopic221)
`    `[ProfDpClass.MProfDp.MDpeRespMSACXConfReadPos](#chmtopic232)
`    `[ProfDpClass.MProfDp.MDpeRespMSACXConfWritePos](#chmtopic243)
# **See Also**
[MProfDp.MDpeRespBase Members](#chmtopic133)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark428"></a>Send comments on this topic to <a name="chmbookmark429"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic133"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespBase Members|
|[MProfDp.MDpeRespBase Class](#chmtopic132)  [Constructors](#chmbookmark430)  [Methods](#chmbookmark431)  [Fields](#chmbookmark432)  [See Also](#chmbookmark433)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespBase](#chmtopic132) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespBase](#chmtopic134)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). |
# **See Also**
[MProfDp.MDpeRespBase Class](#chmtopic132)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark434"></a>Send comments on this topic to <a name="chmbookmark435"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic134"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespBase Constructor |
|[MProfDp.MDpeRespBase Class](#chmtopic132)  [See Also](#chmbookmark436)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**protected**:</p><p>MDpeRespBase()</p>|
# **See Also**
[MProfDp.MDpeRespBase Class](#chmtopic132)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark437"></a>Send comments on this topic to <a name="chmbookmark438"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic135"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespBase Fields|
|[MProfDp.MDpeRespBase Class](#chmtopic132)  [See Also](#chmbookmark439)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespBase](#chmtopic132) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). |
# **See Also**
[MProfDp.MDpeRespBase Class](#chmtopic132)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark440"></a>Send comments on this topic to <a name="chmbookmark441"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic136"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespBase.m\_CRef Field|
|[MProfDp.MDpeRespBase Class](#chmtopic132)  [See Also](#chmbookmark442)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[int](http://msdn2.microsoft.com/en-us/library/td2s409d) m\_CRef</p>|
# **See Also**
[MProfDp.MDpeRespBase Class](#chmtopic132)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPECreateConnection(Int32)](#chmtopic12)

!

<a name="chmbookmark443"></a>Send comments on this topic to <a name="chmbookmark444"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic137"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespBase Methods |
|[MProfDp.MDpeRespBase Class](#chmtopic132)  [See Also](#chmbookmark445)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespBase](#chmtopic132) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespBase Class](#chmtopic132)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark446"></a>Send comments on this topic to <a name="chmbookmark447"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic138"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespConfNegBase Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic139)  [See Also](#chmbookmark448)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE negative confirmation (base class), received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespConfNegBase : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespConfNegBase**
`      `[ProfDpClass.MProfDp.MDpeRespMSAC2ConfInitNeg](#chmtopic168)
`      `[ProfDpClass.MProfDp.MDpeRespMSAC2ConfTransNeg](#chmtopic191)
`      `[ProfDpClass.MProfDp.MDpeRespMSACXConfReadNeg](#chmtopic227)
`      `[ProfDpClass.MProfDp.MDpeRespMSACXConfWriteNeg](#chmtopic238)
# **See Also**
[MProfDp.MDpeRespConfNegBase Members](#chmtopic139)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark449"></a>Send comments on this topic to <a name="chmbookmark450"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic139"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespConfNegBase Members|
|[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)  [Constructors](#chmbookmark451)  [Methods](#chmbookmark452)  [Fields](#chmbookmark453)  [See Also](#chmbookmark454)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespConfNegBase](#chmtopic138) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespConfNegBase](#chmtopic140)|Protected constructor, only create derived classes. |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ErrorCode1](#chmtopic142)|Error code 1 |
|!|[m_ErrorCode2](#chmtopic143)|Error code 2 |
|!|[m_ErrorDecode](#chmtopic144)|Error decode |
# **See Also**
[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark455"></a>Send comments on this topic to <a name="chmbookmark456"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic140"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespConfNegBase Constructor |
|[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)  [See Also](#chmbookmark457)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Protected constructor, only create derived classes. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**protected**:</p><p>MDpeRespConfNegBase()</p>|
# **See Also**
[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark458"></a>Send comments on this topic to <a name="chmbookmark459"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic141"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespConfNegBase Fields|
|[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)  [See Also](#chmbookmark460)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespConfNegBase](#chmtopic138) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ErrorCode1](#chmtopic142)|Error code 1 |
|!|[m_ErrorCode2](#chmtopic143)|Error code 2 |
|!|[m_ErrorDecode](#chmtopic144)|Error decode |
# **See Also**
[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark461"></a>Send comments on this topic to <a name="chmbookmark462"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic142"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespConfNegBase.m\_ErrorCode1 Field|
|[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)  [See Also](#chmbookmark463)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Error code 1 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_ErrorCode1</p>|
# **See Also**
[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark464"></a>Send comments on this topic to <a name="chmbookmark465"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic143"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespConfNegBase.m\_ErrorCode2 Field|
|[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)  [See Also](#chmbookmark466)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Error code 2 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_ErrorCode2</p>|
# **See Also**
[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark467"></a>Send comments on this topic to <a name="chmbookmark468"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic144"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespConfNegBase.m\_ErrorDecode Field|
|[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)  [See Also](#chmbookmark469)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Error decode 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_ErrorDecode</p>|
# **See Also**
[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark470"></a>Send comments on this topic to <a name="chmbookmark471"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic145"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespConfNegBase Methods |
|[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)  [See Also](#chmbookmark472)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespConfNegBase](#chmtopic138) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespConfNegBase Class](#chmtopic138)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark473"></a>Send comments on this topic to <a name="chmbookmark474"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic146"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiFault Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic147)  [See Also](#chmbookmark475)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC1 fault indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMASC1IndiFault : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMASC1IndiFault**
# **See Also**
[MProfDp.MDpeRespMASC1IndiFault Members](#chmtopic147)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark476"></a>Send comments on this topic to <a name="chmbookmark477"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic147"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiFault Members|
|[MProfDp.MDpeRespMASC1IndiFault Class](#chmtopic146)  [Constructors](#chmbookmark478)  [Methods](#chmbookmark479)  [Fields](#chmbookmark480)  [See Also](#chmbookmark481)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMASC1IndiFault](#chmtopic146) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMASC1IndiFault](#chmtopic148)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_Status](#chmtopic150)|Status |
# **See Also**
[MProfDp.MDpeRespMASC1IndiFault Class](#chmtopic146)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark482"></a>Send comments on this topic to <a name="chmbookmark483"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic148"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiFault Constructor |
|[MProfDp.MDpeRespMASC1IndiFault Class](#chmtopic146)  [See Also](#chmbookmark484)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMASC1IndiFault()</p>|
# **See Also**
[MProfDp.MDpeRespMASC1IndiFault Class](#chmtopic146)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark485"></a>Send comments on this topic to <a name="chmbookmark486"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic149"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiFault Fields|
|[MProfDp.MDpeRespMASC1IndiFault Class](#chmtopic146)  [See Also](#chmbookmark487)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMASC1IndiFault](#chmtopic146) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_Status](#chmtopic150)|Status |
# **See Also**
[MProfDp.MDpeRespMASC1IndiFault Class](#chmtopic146)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark488"></a>Send comments on this topic to <a name="chmbookmark489"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic150"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiFault.m\_Status Field|
|[MProfDp.MDpeRespMASC1IndiFault Class](#chmtopic146)  [See Also](#chmbookmark490)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Status 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[MProfDp.MDpeFaultCodes](#chmtopic75) m\_Status</p>|
# **See Also**
[MProfDp.MDpeRespMASC1IndiFault Class](#chmtopic146)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark491"></a>Send comments on this topic to <a name="chmbookmark492"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic151"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiFault Methods |
|[MProfDp.MDpeRespMASC1IndiFault Class](#chmtopic146)  [See Also](#chmbookmark493)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMASC1IndiFault](#chmtopic146) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMASC1IndiFault Class](#chmtopic146)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark494"></a>Send comments on this topic to <a name="chmbookmark495"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic152"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiReject Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic153)  [See Also](#chmbookmark496)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC1 reject indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMASC1IndiReject : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMASC1IndiReject**
# **See Also**
[MProfDp.MDpeRespMASC1IndiReject Members](#chmtopic153)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark497"></a>Send comments on this topic to <a name="chmbookmark498"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic153"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiReject Members|
|[MProfDp.MDpeRespMASC1IndiReject Class](#chmtopic152)  [Constructors](#chmbookmark499)  [Methods](#chmbookmark500)  [Fields](#chmbookmark501)  [See Also](#chmbookmark502)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMASC1IndiReject](#chmtopic152) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMASC1IndiReject](#chmtopic154)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_Status](#chmtopic156)|Status |
# **See Also**
[MProfDp.MDpeRespMASC1IndiReject Class](#chmtopic152)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark503"></a>Send comments on this topic to <a name="chmbookmark504"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic154"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiReject Constructor |
|[MProfDp.MDpeRespMASC1IndiReject Class](#chmtopic152)  [See Also](#chmbookmark505)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMASC1IndiReject()</p>|
# **See Also**
[MProfDp.MDpeRespMASC1IndiReject Class](#chmtopic152)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark506"></a>Send comments on this topic to <a name="chmbookmark507"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic155"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiReject Fields|
|[MProfDp.MDpeRespMASC1IndiReject Class](#chmtopic152)  [See Also](#chmbookmark508)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMASC1IndiReject](#chmtopic152) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_Status](#chmtopic156)|Status |
# **See Also**
[MProfDp.MDpeRespMASC1IndiReject Class](#chmtopic152)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark509"></a>Send comments on this topic to <a name="chmbookmark510"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic156"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiReject.m\_Status Field|
|[MProfDp.MDpeRespMASC1IndiReject Class](#chmtopic152)  [See Also](#chmbookmark511)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Status 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[MProfDp.MDpeRejectCodes](#chmtopic76) m\_Status</p>|
# **See Also**
[MProfDp.MDpeRespMASC1IndiReject Class](#chmtopic152)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark512"></a>Send comments on this topic to <a name="chmbookmark513"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic157"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiReject Methods |
|[MProfDp.MDpeRespMASC1IndiReject Class](#chmtopic152)  [See Also](#chmbookmark514)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMASC1IndiReject](#chmtopic152) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMASC1IndiReject Class](#chmtopic152)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark515"></a>Send comments on this topic to <a name="chmbookmark516"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic158"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiStarted Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic159)  [See Also](#chmbookmark517)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC1 started indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMASC1IndiStarted : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMASC1IndiStarted**
# **See Also**
[MProfDp.MDpeRespMASC1IndiStarted Members](#chmtopic159)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark518"></a>Send comments on this topic to <a name="chmbookmark519"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic159"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiStarted Members|
|[MProfDp.MDpeRespMASC1IndiStarted Class](#chmtopic158)  [Constructors](#chmbookmark520)  [Methods](#chmbookmark521)  [Fields](#chmbookmark522)  [See Also](#chmbookmark523)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMASC1IndiStarted](#chmtopic158) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMASC1IndiStarted](#chmtopic160)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
# **See Also**
[MProfDp.MDpeRespMASC1IndiStarted Class](#chmtopic158)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark524"></a>Send comments on this topic to <a name="chmbookmark525"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic160"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiStarted Constructor |
|[MProfDp.MDpeRespMASC1IndiStarted Class](#chmtopic158)  [See Also](#chmbookmark526)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMASC1IndiStarted()</p>|
# **See Also**
[MProfDp.MDpeRespMASC1IndiStarted Class](#chmtopic158)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark527"></a>Send comments on this topic to <a name="chmbookmark528"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic161"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiStarted Fields|
|[MProfDp.MDpeRespMASC1IndiStarted Class](#chmtopic158)  [See Also](#chmbookmark529)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMASC1IndiStarted](#chmtopic158) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
# **See Also**
[MProfDp.MDpeRespMASC1IndiStarted Class](#chmtopic158)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark530"></a>Send comments on this topic to <a name="chmbookmark531"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic162"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiStarted Methods |
|[MProfDp.MDpeRespMASC1IndiStarted Class](#chmtopic158)  [See Also](#chmbookmark532)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMASC1IndiStarted](#chmtopic158) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMASC1IndiStarted Class](#chmtopic158)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark533"></a>Send comments on this topic to <a name="chmbookmark534"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic163"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiStopped Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic164)  [See Also](#chmbookmark535)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC1 stopped indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMASC1IndiStopped : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMASC1IndiStopped**
# **See Also**
[MProfDp.MDpeRespMASC1IndiStopped Members](#chmtopic164)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark536"></a>Send comments on this topic to <a name="chmbookmark537"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic164"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiStopped Members|
|[MProfDp.MDpeRespMASC1IndiStopped Class](#chmtopic163)  [Constructors](#chmbookmark538)  [Methods](#chmbookmark539)  [Fields](#chmbookmark540)  [See Also](#chmbookmark541)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMASC1IndiStopped](#chmtopic163) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMASC1IndiStopped](#chmtopic165)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
# **See Also**
[MProfDp.MDpeRespMASC1IndiStopped Class](#chmtopic163)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark542"></a>Send comments on this topic to <a name="chmbookmark543"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic165"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiStopped Constructor |
|[MProfDp.MDpeRespMASC1IndiStopped Class](#chmtopic163)  [See Also](#chmbookmark544)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMASC1IndiStopped()</p>|
# **See Also**
[MProfDp.MDpeRespMASC1IndiStopped Class](#chmtopic163)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark545"></a>Send comments on this topic to <a name="chmbookmark546"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic166"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiStopped Fields|
|[MProfDp.MDpeRespMASC1IndiStopped Class](#chmtopic163)  [See Also](#chmbookmark547)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMASC1IndiStopped](#chmtopic163) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
# **See Also**
[MProfDp.MDpeRespMASC1IndiStopped Class](#chmtopic163)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark548"></a>Send comments on this topic to <a name="chmbookmark549"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic167"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMASC1IndiStopped Methods |
|[MProfDp.MDpeRespMASC1IndiStopped Class](#chmtopic163)  [See Also](#chmbookmark550)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMASC1IndiStopped](#chmtopic163) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMASC1IndiStopped Class](#chmtopic163)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark551"></a>Send comments on this topic to <a name="chmbookmark552"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic168"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitNeg Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic169)  [See Also](#chmbookmark553)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC2 init negative confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSAC2ConfInitNeg : **public** [MProfDp.MDpeRespConfNegBase](#chmtopic138)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `[ProfDpClass.MProfDp.MDpeRespConfNegBase](#chmtopic138)
`      `**ProfDpClass.MProfDp.MDpeRespMSAC2ConfInitNeg**
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitNeg Members](#chmtopic169)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark554"></a>Send comments on this topic to <a name="chmbookmark555"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic169"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitNeg Members|
|[MProfDp.MDpeRespMSAC2ConfInitNeg Class](#chmtopic168)  [Constructors](#chmbookmark556)  [Methods](#chmbookmark557)  [Fields](#chmbookmark558)  [See Also](#chmbookmark559)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSAC2ConfInitNeg](#chmtopic168) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSAC2ConfInitNeg](#chmtopic170)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ErrorCode1](#chmtopic142)|<p>Error code 1 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorCode2](#chmtopic143)|<p>Error code 2 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorDecode](#chmtopic144)|<p>Error decode </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitNeg Class](#chmtopic168)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark560"></a>Send comments on this topic to <a name="chmbookmark561"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic170"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitNeg Constructor |
|[MProfDp.MDpeRespMSAC2ConfInitNeg Class](#chmtopic168)  [See Also](#chmbookmark562)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSAC2ConfInitNeg()</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitNeg Class](#chmtopic168)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark563"></a>Send comments on this topic to <a name="chmbookmark564"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic171"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitNeg Fields|
|[MProfDp.MDpeRespMSAC2ConfInitNeg Class](#chmtopic168)  [See Also](#chmbookmark565)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2ConfInitNeg](#chmtopic168) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ErrorCode1](#chmtopic142)|<p>Error code 1 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorCode2](#chmtopic143)|<p>Error code 2 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorDecode](#chmtopic144)|<p>Error decode </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitNeg Class](#chmtopic168)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark566"></a>Send comments on this topic to <a name="chmbookmark567"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic172"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitNeg Methods |
|[MProfDp.MDpeRespMSAC2ConfInitNeg Class](#chmtopic168)  [See Also](#chmbookmark568)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2ConfInitNeg](#chmtopic168) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitNeg Class](#chmtopic168)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark569"></a>Send comments on this topic to <a name="chmbookmark570"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic173"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic174)  [See Also](#chmbookmark571)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC2 init positive confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSAC2ConfInitPos : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMSAC2ConfInitPos**
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Members](#chmtopic174)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark572"></a>Send comments on this topic to <a name="chmbookmark573"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic174"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos Members|
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [Constructors](#chmbookmark574)  [Methods](#chmbookmark575)  [Fields](#chmbookmark576)  [See Also](#chmbookmark577)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSAC2ConfInitPos](#chmtopic173) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSAC2ConfInitPos](#chmtopic175)|Public constructor, initializes [m_AddAddrParam](#chmtopic177). |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_AddAddrParam](#chmtopic177)|Additional address parameter |
|!|[m_CRef](#chmtopic178)|Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). |
|!|[m_FeaturesSupported1](#chmtopic179)|Features supported 1 |
|!|[m_FeaturesSupported2](#chmtopic180)|Features supported 2 |
|!|[m_MaxLenDataUnit](#chmtopic181)|Max len data unit |
|!|[m_ProfileFeaturesSupported1](#chmtopic182)|Profile features supported 1 |
|!|[m_ProfileFeaturesSupported2](#chmtopic183)|Profile features supported 2 |
|!|[m_ProfileIdentNumber](#chmtopic184)|Profile ident number |
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark578"></a>Send comments on this topic to <a name="chmbookmark579"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic175"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos Constructor |
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [See Also](#chmbookmark580)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor, initializes [m_AddAddrParam](#chmtopic177). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSAC2ConfInitPos()</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDpeRespMSAC2ConfInitPos.m_AddAddrParam](#chmtopic177)

!

<a name="chmbookmark581"></a>Send comments on this topic to <a name="chmbookmark582"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic176"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos Fields|
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [See Also](#chmbookmark583)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2ConfInitPos](#chmtopic173) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_AddAddrParam](#chmtopic177)|Additional address parameter |
|!|[m_CRef](#chmtopic178)|Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). |
|!|[m_FeaturesSupported1](#chmtopic179)|Features supported 1 |
|!|[m_FeaturesSupported2](#chmtopic180)|Features supported 2 |
|!|[m_MaxLenDataUnit](#chmtopic181)|Max len data unit |
|!|[m_ProfileFeaturesSupported1](#chmtopic182)|Profile features supported 1 |
|!|[m_ProfileFeaturesSupported2](#chmtopic183)|Profile features supported 2 |
|!|[m_ProfileIdentNumber](#chmtopic184)|Profile ident number |
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark584"></a>Send comments on this topic to <a name="chmbookmark585"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic177"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos.m\_AddAddrParam Field|
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [See Also](#chmbookmark586)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Additional address parameter 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[MProfDp.MDpeAddAddrParam](#chmtopic62)^ m\_AddAddrParam</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark587"></a>Send comments on this topic to <a name="chmbookmark588"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic178"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos.m\_CRef Field|
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [See Also](#chmbookmark589)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[int](http://msdn2.microsoft.com/en-us/library/td2s409d) m\_CRef</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPECreateConnection(Int32)](#chmtopic12)

!

<a name="chmbookmark590"></a>Send comments on this topic to <a name="chmbookmark591"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic179"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos.m\_FeaturesSupported1 Field|
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [See Also](#chmbookmark592)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Features supported 1 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_FeaturesSupported1</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark593"></a>Send comments on this topic to <a name="chmbookmark594"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic180"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos.m\_FeaturesSupported2 Field|
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [See Also](#chmbookmark595)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Features supported 2 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_FeaturesSupported2</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark596"></a>Send comments on this topic to <a name="chmbookmark597"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic181"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos.m\_MaxLenDataUnit Field|
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [See Also](#chmbookmark598)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Max len data unit 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_MaxLenDataUnit</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark599"></a>Send comments on this topic to <a name="chmbookmark600"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic182"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos.m\_ProfileFeaturesSupported1 Field|
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [See Also](#chmbookmark601)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Profile features supported 1 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_ProfileFeaturesSupported1</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark602"></a>Send comments on this topic to <a name="chmbookmark603"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic183"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos.m\_ProfileFeaturesSupported2 Field|
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [See Also](#chmbookmark604)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Profile features supported 2 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_ProfileFeaturesSupported2</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark605"></a>Send comments on this topic to <a name="chmbookmark606"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic184"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos.m\_ProfileIdentNumber Field|
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [See Also](#chmbookmark607)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Profile ident number 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[int](http://msdn2.microsoft.com/en-us/library/td2s409d) m\_ProfileIdentNumber</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark608"></a>Send comments on this topic to <a name="chmbookmark609"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic185"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfInitPos Methods |
|[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)  [See Also](#chmbookmark610)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2ConfInitPos](#chmtopic173) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfInitPos Class](#chmtopic173)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark611"></a>Send comments on this topic to <a name="chmbookmark612"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic186"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfReset Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic187)  [See Also](#chmbookmark613)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC2 reset confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSAC2ConfReset : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMSAC2ConfReset**
# **See Also**
[MProfDp.MDpeRespMSAC2ConfReset Members](#chmtopic187)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark614"></a>Send comments on this topic to <a name="chmbookmark615"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic187"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfReset Members|
|[MProfDp.MDpeRespMSAC2ConfReset Class](#chmtopic186)  [Constructors](#chmbookmark616)  [Methods](#chmbookmark617)  [Fields](#chmbookmark618)  [See Also](#chmbookmark619)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSAC2ConfReset](#chmtopic186) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSAC2ConfReset](#chmtopic188)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfReset Class](#chmtopic186)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark620"></a>Send comments on this topic to <a name="chmbookmark621"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic188"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfReset Constructor |
|[MProfDp.MDpeRespMSAC2ConfReset Class](#chmtopic186)  [See Also](#chmbookmark622)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSAC2ConfReset()</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfReset Class](#chmtopic186)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark623"></a>Send comments on this topic to <a name="chmbookmark624"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic189"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfReset Fields|
|[MProfDp.MDpeRespMSAC2ConfReset Class](#chmtopic186)  [See Also](#chmbookmark625)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2ConfReset](#chmtopic186) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfReset Class](#chmtopic186)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark626"></a>Send comments on this topic to <a name="chmbookmark627"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic190"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfReset Methods |
|[MProfDp.MDpeRespMSAC2ConfReset Class](#chmtopic186)  [See Also](#chmbookmark628)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2ConfReset](#chmtopic186) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfReset Class](#chmtopic186)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark629"></a>Send comments on this topic to <a name="chmbookmark630"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic191"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfTransNeg Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic192)  [See Also](#chmbookmark631)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC2 data transport negative confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSAC2ConfTransNeg : **public** [MProfDp.MDpeRespConfNegBase](#chmtopic138)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `[ProfDpClass.MProfDp.MDpeRespConfNegBase](#chmtopic138)
`      `**ProfDpClass.MProfDp.MDpeRespMSAC2ConfTransNeg**
# **See Also**
[MProfDp.MDpeRespMSAC2ConfTransNeg Members](#chmtopic192)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark632"></a>Send comments on this topic to <a name="chmbookmark633"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic192"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfTransNeg Members|
|[MProfDp.MDpeRespMSAC2ConfTransNeg Class](#chmtopic191)  [Constructors](#chmbookmark634)  [Methods](#chmbookmark635)  [Fields](#chmbookmark636)  [See Also](#chmbookmark637)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSAC2ConfTransNeg](#chmtopic191) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSAC2ConfTransNeg](#chmtopic193)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ErrorCode1](#chmtopic142)|<p>Error code 1 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorCode2](#chmtopic143)|<p>Error code 2 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorDecode](#chmtopic144)|<p>Error decode </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfTransNeg Class](#chmtopic191)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark638"></a>Send comments on this topic to <a name="chmbookmark639"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic193"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfTransNeg Constructor |
|[MProfDp.MDpeRespMSAC2ConfTransNeg Class](#chmtopic191)  [See Also](#chmbookmark640)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSAC2ConfTransNeg()</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfTransNeg Class](#chmtopic191)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark641"></a>Send comments on this topic to <a name="chmbookmark642"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic194"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfTransNeg Fields|
|[MProfDp.MDpeRespMSAC2ConfTransNeg Class](#chmtopic191)  [See Also](#chmbookmark643)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2ConfTransNeg](#chmtopic191) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ErrorCode1](#chmtopic142)|<p>Error code 1 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorCode2](#chmtopic143)|<p>Error code 2 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorDecode](#chmtopic144)|<p>Error decode </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfTransNeg Class](#chmtopic191)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark644"></a>Send comments on this topic to <a name="chmbookmark645"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic195"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfTransNeg Methods |
|[MProfDp.MDpeRespMSAC2ConfTransNeg Class](#chmtopic191)  [See Also](#chmbookmark646)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2ConfTransNeg](#chmtopic191) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfTransNeg Class](#chmtopic191)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark647"></a>Send comments on this topic to <a name="chmbookmark648"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic196"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfTransPos Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic197)  [See Also](#chmbookmark649)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC2 data transport positive confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSAC2ConfTransPos : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMSAC2ConfTransPos**
# **See Also**
[MProfDp.MDpeRespMSAC2ConfTransPos Members](#chmtopic197)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark650"></a>Send comments on this topic to <a name="chmbookmark651"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic197"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfTransPos Members|
|[MProfDp.MDpeRespMSAC2ConfTransPos Class](#chmtopic196)  [Constructors](#chmbookmark652)  [Methods](#chmbookmark653)  [Fields](#chmbookmark654)  [See Also](#chmbookmark655)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSAC2ConfTransPos](#chmtopic196) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSAC2ConfTransPos](#chmtopic198)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_Data](#chmtopic200)|Data |
# **See Also**
[MProfDp.MDpeRespMSAC2ConfTransPos Class](#chmtopic196)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark656"></a>Send comments on this topic to <a name="chmbookmark657"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic198"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfTransPos Constructor |
|[MProfDp.MDpeRespMSAC2ConfTransPos Class](#chmtopic196)  [See Also](#chmbookmark658)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSAC2ConfTransPos()</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfTransPos Class](#chmtopic196)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark659"></a>Send comments on this topic to <a name="chmbookmark660"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic199"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfTransPos Fields|
|[MProfDp.MDpeRespMSAC2ConfTransPos Class](#chmtopic196)  [See Also](#chmbookmark661)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2ConfTransPos](#chmtopic196) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_Data](#chmtopic200)|Data |
# **See Also**
[MProfDp.MDpeRespMSAC2ConfTransPos Class](#chmtopic196)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark662"></a>Send comments on this topic to <a name="chmbookmark663"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic200"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfTransPos.m\_Data Field|
|[MProfDp.MDpeRespMSAC2ConfTransPos Class](#chmtopic196)  [See Also](#chmbookmark664)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_Data</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfTransPos Class](#chmtopic196)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark665"></a>Send comments on this topic to <a name="chmbookmark666"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic201"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2ConfTransPos Methods |
|[MProfDp.MDpeRespMSAC2ConfTransPos Class](#chmtopic196)  [See Also](#chmbookmark667)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2ConfTransPos](#chmtopic196) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSAC2ConfTransPos Class](#chmtopic196)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark668"></a>Send comments on this topic to <a name="chmbookmark669"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic202"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiAbort Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic203)  [See Also](#chmbookmark670)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC2 abort indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSAC2IndiAbort : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMSAC2IndiAbort**
# **See Also**
[MProfDp.MDpeRespMSAC2IndiAbort Members](#chmtopic203)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark671"></a>Send comments on this topic to <a name="chmbookmark672"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic203"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiAbort Members|
|[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)  [Constructors](#chmbookmark673)  [Methods](#chmbookmark674)  [Fields](#chmbookmark675)  [See Also](#chmbookmark676)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSAC2IndiAbort](#chmtopic202) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSAC2IndiAbort](#chmtopic204)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_AdditionalDetail](#chmtopic206)|Additional detail |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_LocallyGenerated](#chmtopic207)|True=Abort locally generated |
|!|[m_ReasonCode](#chmtopic208)|Reason code |
|!|[m_Subnet](#chmtopic209)|Subnet |
# **See Also**
[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark677"></a>Send comments on this topic to <a name="chmbookmark678"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic204"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiAbort Constructor |
|[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)  [See Also](#chmbookmark679)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSAC2IndiAbort()</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark680"></a>Send comments on this topic to <a name="chmbookmark681"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic205"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiAbort Fields|
|[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)  [See Also](#chmbookmark682)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2IndiAbort](#chmtopic202) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_AdditionalDetail](#chmtopic206)|Additional detail |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_LocallyGenerated](#chmtopic207)|True=Abort locally generated |
|!|[m_ReasonCode](#chmtopic208)|Reason code |
|!|[m_Subnet](#chmtopic209)|Subnet |
# **See Also**
[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark683"></a>Send comments on this topic to <a name="chmbookmark684"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic206"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiAbort.m\_AdditionalDetail Field|
|[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)  [See Also](#chmbookmark685)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Additional detail 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[int](http://msdn2.microsoft.com/en-us/library/td2s409d) m\_AdditionalDetail</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark686"></a>Send comments on this topic to <a name="chmbookmark687"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic207"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiAbort.m\_LocallyGenerated Field|
|[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)  [See Also](#chmbookmark688)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
True=Abort locally generated 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[bool](http://msdn2.microsoft.com/en-us/library/a28wyd50) m\_LocallyGenerated</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark689"></a>Send comments on this topic to <a name="chmbookmark690"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic208"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiAbort.m\_ReasonCode Field|
|[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)  [See Also](#chmbookmark691)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Reason code 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_ReasonCode</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark692"></a>Send comments on this topic to <a name="chmbookmark693"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic209"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiAbort.m\_Subnet Field|
|[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)  [See Also](#chmbookmark694)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Subnet 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_Subnet</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark695"></a>Send comments on this topic to <a name="chmbookmark696"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic210"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiAbort Methods |
|[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)  [See Also](#chmbookmark697)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2IndiAbort](#chmtopic202) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiAbort Class](#chmtopic202)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark698"></a>Send comments on this topic to <a name="chmbookmark699"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic211"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiClosed Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic212)  [See Also](#chmbookmark700)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC2 closed indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSAC2IndiClosed : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMSAC2IndiClosed**
# **See Also**
[MProfDp.MDpeRespMSAC2IndiClosed Members](#chmtopic212)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark701"></a>Send comments on this topic to <a name="chmbookmark702"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic212"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiClosed Members|
|[MProfDp.MDpeRespMSAC2IndiClosed Class](#chmtopic211)  [Constructors](#chmbookmark703)  [Methods](#chmbookmark704)  [Fields](#chmbookmark705)  [See Also](#chmbookmark706)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSAC2IndiClosed](#chmtopic211) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSAC2IndiClosed](#chmtopic213)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiClosed Class](#chmtopic211)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark707"></a>Send comments on this topic to <a name="chmbookmark708"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic213"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiClosed Constructor |
|[MProfDp.MDpeRespMSAC2IndiClosed Class](#chmtopic211)  [See Also](#chmbookmark709)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSAC2IndiClosed()</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiClosed Class](#chmtopic211)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark710"></a>Send comments on this topic to <a name="chmbookmark711"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic214"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiClosed Fields|
|[MProfDp.MDpeRespMSAC2IndiClosed Class](#chmtopic211)  [See Also](#chmbookmark712)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2IndiClosed](#chmtopic211) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiClosed Class](#chmtopic211)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark713"></a>Send comments on this topic to <a name="chmbookmark714"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic215"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiClosed Methods |
|[MProfDp.MDpeRespMSAC2IndiClosed Class](#chmtopic211)  [See Also](#chmbookmark715)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2IndiClosed](#chmtopic211) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiClosed Class](#chmtopic211)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark716"></a>Send comments on this topic to <a name="chmbookmark717"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic216"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiFault Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic217)  [See Also](#chmbookmark718)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC2 fault indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSAC2IndiFault : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMSAC2IndiFault**
# **See Also**
[MProfDp.MDpeRespMSAC2IndiFault Members](#chmtopic217)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark719"></a>Send comments on this topic to <a name="chmbookmark720"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic217"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiFault Members|
|[MProfDp.MDpeRespMSAC2IndiFault Class](#chmtopic216)  [Constructors](#chmbookmark721)  [Methods](#chmbookmark722)  [Fields](#chmbookmark723)  [See Also](#chmbookmark724)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSAC2IndiFault](#chmtopic216) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSAC2IndiFault](#chmtopic218)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiFault Class](#chmtopic216)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark725"></a>Send comments on this topic to <a name="chmbookmark726"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic218"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiFault Constructor |
|[MProfDp.MDpeRespMSAC2IndiFault Class](#chmtopic216)  [See Also](#chmbookmark727)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSAC2IndiFault()</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiFault Class](#chmtopic216)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark728"></a>Send comments on this topic to <a name="chmbookmark729"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic219"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiFault Fields|
|[MProfDp.MDpeRespMSAC2IndiFault Class](#chmtopic216)  [See Also](#chmbookmark730)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2IndiFault](#chmtopic216) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiFault Class](#chmtopic216)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark731"></a>Send comments on this topic to <a name="chmbookmark732"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic220"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiFault Methods |
|[MProfDp.MDpeRespMSAC2IndiFault Class](#chmtopic216)  [See Also](#chmbookmark733)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2IndiFault](#chmtopic216) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiFault Class](#chmtopic216)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark734"></a>Send comments on this topic to <a name="chmbookmark735"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic221"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiReject Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic222)  [See Also](#chmbookmark736)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC2 reject indication, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSAC2IndiReject : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMSAC2IndiReject**
# **See Also**
[MProfDp.MDpeRespMSAC2IndiReject Members](#chmtopic222)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark737"></a>Send comments on this topic to <a name="chmbookmark738"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic222"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiReject Members|
|[MProfDp.MDpeRespMSAC2IndiReject Class](#chmtopic221)  [Constructors](#chmbookmark739)  [Methods](#chmbookmark740)  [Fields](#chmbookmark741)  [See Also](#chmbookmark742)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSAC2IndiReject](#chmtopic221) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSAC2IndiReject](#chmtopic223)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ReasonCode](#chmtopic225)|Reason code |
# **See Also**
[MProfDp.MDpeRespMSAC2IndiReject Class](#chmtopic221)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark743"></a>Send comments on this topic to <a name="chmbookmark744"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic223"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiReject Constructor |
|[MProfDp.MDpeRespMSAC2IndiReject Class](#chmtopic221)  [See Also](#chmbookmark745)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSAC2IndiReject()</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiReject Class](#chmtopic221)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark746"></a>Send comments on this topic to <a name="chmbookmark747"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic224"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiReject Fields|
|[MProfDp.MDpeRespMSAC2IndiReject Class](#chmtopic221)  [See Also](#chmbookmark748)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2IndiReject](#chmtopic221) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ReasonCode](#chmtopic225)|Reason code |
# **See Also**
[MProfDp.MDpeRespMSAC2IndiReject Class](#chmtopic221)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark749"></a>Send comments on this topic to <a name="chmbookmark750"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic225"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiReject.m\_ReasonCode Field|
|[MProfDp.MDpeRespMSAC2IndiReject Class](#chmtopic221)  [See Also](#chmbookmark751)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Reason code 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[MProfDp.MDpeRejectCodes](#chmtopic76) m\_ReasonCode</p>|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiReject Class](#chmtopic221)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark752"></a>Send comments on this topic to <a name="chmbookmark753"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic226"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSAC2IndiReject Methods |
|[MProfDp.MDpeRespMSAC2IndiReject Class](#chmtopic221)  [See Also](#chmbookmark754)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSAC2IndiReject](#chmtopic221) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSAC2IndiReject Class](#chmtopic221)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark755"></a>Send comments on this topic to <a name="chmbookmark756"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic227"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfReadNeg Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic228)  [See Also](#chmbookmark757)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC1+2 read negative confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSACXConfReadNeg : **public** [MProfDp.MDpeRespConfNegBase](#chmtopic138)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `[ProfDpClass.MProfDp.MDpeRespConfNegBase](#chmtopic138)
`      `**ProfDpClass.MProfDp.MDpeRespMSACXConfReadNeg**
# **See Also**
[MProfDp.MDpeRespMSACXConfReadNeg Members](#chmtopic228)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark758"></a>Send comments on this topic to <a name="chmbookmark759"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic228"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfReadNeg Members|
|[MProfDp.MDpeRespMSACXConfReadNeg Class](#chmtopic227)  [Constructors](#chmbookmark760)  [Methods](#chmbookmark761)  [Fields](#chmbookmark762)  [See Also](#chmbookmark763)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSACXConfReadNeg](#chmtopic227) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSACXConfReadNeg](#chmtopic229)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ErrorCode1](#chmtopic142)|<p>Error code 1 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorCode2](#chmtopic143)|<p>Error code 2 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorDecode](#chmtopic144)|<p>Error decode </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
# **See Also**
[MProfDp.MDpeRespMSACXConfReadNeg Class](#chmtopic227)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark764"></a>Send comments on this topic to <a name="chmbookmark765"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic229"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfReadNeg Constructor |
|[MProfDp.MDpeRespMSACXConfReadNeg Class](#chmtopic227)  [See Also](#chmbookmark766)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSACXConfReadNeg()</p>|
# **See Also**
[MProfDp.MDpeRespMSACXConfReadNeg Class](#chmtopic227)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark767"></a>Send comments on this topic to <a name="chmbookmark768"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic230"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfReadNeg Fields|
|[MProfDp.MDpeRespMSACXConfReadNeg Class](#chmtopic227)  [See Also](#chmbookmark769)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSACXConfReadNeg](#chmtopic227) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ErrorCode1](#chmtopic142)|<p>Error code 1 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorCode2](#chmtopic143)|<p>Error code 2 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorDecode](#chmtopic144)|<p>Error decode </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
# **See Also**
[MProfDp.MDpeRespMSACXConfReadNeg Class](#chmtopic227)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark770"></a>Send comments on this topic to <a name="chmbookmark771"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic231"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfReadNeg Methods |
|[MProfDp.MDpeRespMSACXConfReadNeg Class](#chmtopic227)  [See Also](#chmbookmark772)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSACXConfReadNeg](#chmtopic227) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSACXConfReadNeg Class](#chmtopic227)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark773"></a>Send comments on this topic to <a name="chmbookmark774"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic232"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfReadPos Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic233)  [See Also](#chmbookmark775)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC1+2 read positive confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSACXConfReadPos : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMSACXConfReadPos**
# **See Also**
[MProfDp.MDpeRespMSACXConfReadPos Members](#chmtopic233)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark776"></a>Send comments on this topic to <a name="chmbookmark777"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic233"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfReadPos Members|
|[MProfDp.MDpeRespMSACXConfReadPos Class](#chmtopic232)  [Constructors](#chmbookmark778)  [Methods](#chmbookmark779)  [Fields](#chmbookmark780)  [See Also](#chmbookmark781)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSACXConfReadPos](#chmtopic232) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSACXConfReadPos](#chmtopic234)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_Data](#chmtopic236)|Data |
# **See Also**
[MProfDp.MDpeRespMSACXConfReadPos Class](#chmtopic232)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark782"></a>Send comments on this topic to <a name="chmbookmark783"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic234"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfReadPos Constructor |
|[MProfDp.MDpeRespMSACXConfReadPos Class](#chmtopic232)  [See Also](#chmbookmark784)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSACXConfReadPos()</p>|
# **See Also**
[MProfDp.MDpeRespMSACXConfReadPos Class](#chmtopic232)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark785"></a>Send comments on this topic to <a name="chmbookmark786"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic235"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfReadPos Fields|
|[MProfDp.MDpeRespMSACXConfReadPos Class](#chmtopic232)  [See Also](#chmbookmark787)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSACXConfReadPos](#chmtopic232) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_Data](#chmtopic236)|Data |
# **See Also**
[MProfDp.MDpeRespMSACXConfReadPos Class](#chmtopic232)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark788"></a>Send comments on this topic to <a name="chmbookmark789"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic236"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfReadPos.m\_Data Field|
|[MProfDp.MDpeRespMSACXConfReadPos Class](#chmtopic232)  [See Also](#chmbookmark790)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_Data</p>|
# **See Also**
[MProfDp.MDpeRespMSACXConfReadPos Class](#chmtopic232)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark791"></a>Send comments on this topic to <a name="chmbookmark792"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic237"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfReadPos Methods |
|[MProfDp.MDpeRespMSACXConfReadPos Class](#chmtopic232)  [See Also](#chmbookmark793)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSACXConfReadPos](#chmtopic232) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSACXConfReadPos Class](#chmtopic232)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark794"></a>Send comments on this topic to <a name="chmbookmark795"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic238"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfWriteNeg Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic239)  [See Also](#chmbookmark796)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC1+2 write negative confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSACXConfWriteNeg : **public** [MProfDp.MDpeRespConfNegBase](#chmtopic138)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `[ProfDpClass.MProfDp.MDpeRespConfNegBase](#chmtopic138)
`      `**ProfDpClass.MProfDp.MDpeRespMSACXConfWriteNeg**
# **See Also**
[MProfDp.MDpeRespMSACXConfWriteNeg Members](#chmtopic239)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark797"></a>Send comments on this topic to <a name="chmbookmark798"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic239"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfWriteNeg Members|
|[MProfDp.MDpeRespMSACXConfWriteNeg Class](#chmtopic238)  [Constructors](#chmbookmark799)  [Methods](#chmbookmark800)  [Fields](#chmbookmark801)  [See Also](#chmbookmark802)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSACXConfWriteNeg](#chmtopic238) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSACXConfWriteNeg](#chmtopic240)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ErrorCode1](#chmtopic142)|<p>Error code 1 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorCode2](#chmtopic143)|<p>Error code 2 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorDecode](#chmtopic144)|<p>Error decode </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
# **See Also**
[MProfDp.MDpeRespMSACXConfWriteNeg Class](#chmtopic238)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark803"></a>Send comments on this topic to <a name="chmbookmark804"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic240"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfWriteNeg Constructor |
|[MProfDp.MDpeRespMSACXConfWriteNeg Class](#chmtopic238)  [See Also](#chmbookmark805)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSACXConfWriteNeg()</p>|
# **See Also**
[MProfDp.MDpeRespMSACXConfWriteNeg Class](#chmtopic238)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark806"></a>Send comments on this topic to <a name="chmbookmark807"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic241"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfWriteNeg Fields|
|[MProfDp.MDpeRespMSACXConfWriteNeg Class](#chmtopic238)  [See Also](#chmbookmark808)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSACXConfWriteNeg](#chmtopic238) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_ErrorCode1](#chmtopic142)|<p>Error code 1 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorCode2](#chmtopic143)|<p>Error code 2 </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
|!|[m_ErrorDecode](#chmtopic144)|<p>Error decode </p><p>(Inherited from [MProfDp.MDpeRespConfNegBase](#chmtopic138).)</p>|
# **See Also**
[MProfDp.MDpeRespMSACXConfWriteNeg Class](#chmtopic238)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark809"></a>Send comments on this topic to <a name="chmbookmark810"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic242"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfWriteNeg Methods |
|[MProfDp.MDpeRespMSACXConfWriteNeg Class](#chmtopic238)  [See Also](#chmbookmark811)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSACXConfWriteNeg](#chmtopic238) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSACXConfWriteNeg Class](#chmtopic238)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark812"></a>Send comments on this topic to <a name="chmbookmark813"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic243"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfWritePos Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic244)  [See Also](#chmbookmark814)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data structure for DPE MASC1+2 write positive confirmation, received with [MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpeRespMSACXConfWritePos : **public** [MProfDp.MDpeRespBase](#chmtopic132)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpeRespBase](#chmtopic132)
`    `**ProfDpClass.MProfDp.MDpeRespMSACXConfWritePos**
# **See Also**
[MProfDp.MDpeRespMSACXConfWritePos Members](#chmtopic244)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPEReadResult(MProfDp.MDpeRespBase)](#chmtopic17)

!

<a name="chmbookmark815"></a>Send comments on this topic to <a name="chmbookmark816"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic244"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfWritePos Members|
|[MProfDp.MDpeRespMSACXConfWritePos Class](#chmtopic243)  [Constructors](#chmbookmark817)  [Methods](#chmbookmark818)  [Fields](#chmbookmark819)  [See Also](#chmbookmark820)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpeRespMSACXConfWritePos](#chmtopic243) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpeRespMSACXConfWritePos](#chmtopic245)|Public constructor |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_Length](#chmtopic247)|Data length |
# **See Also**
[MProfDp.MDpeRespMSACXConfWritePos Class](#chmtopic243)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark821"></a>Send comments on this topic to <a name="chmbookmark822"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic245"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfWritePos Constructor |
|[MProfDp.MDpeRespMSACXConfWritePos Class](#chmtopic243)  [See Also](#chmbookmark823)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Public constructor 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpeRespMSACXConfWritePos()</p>|
# **See Also**
[MProfDp.MDpeRespMSACXConfWritePos Class](#chmtopic243)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark824"></a>Send comments on this topic to <a name="chmbookmark825"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic246"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfWritePos Fields|
|[MProfDp.MDpeRespMSACXConfWritePos Class](#chmtopic243)  [See Also](#chmbookmark826)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSACXConfWritePos](#chmtopic243) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_CRef](#chmtopic136)|<p>Reference handle. For MSAC1 connections this value is identical to the slave address, for MSAC2 connections it's the CRef returned by [MDPECreateConnection(Int32)](#chmtopic12). </p><p>(Inherited from [MProfDp.MDpeRespBase](#chmtopic132).)</p>|
|!|[m_Length](#chmtopic247)|Data length |
# **See Also**
[MProfDp.MDpeRespMSACXConfWritePos Class](#chmtopic243)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark827"></a>Send comments on this topic to <a name="chmbookmark828"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic247"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfWritePos.m\_Length Field|
|[MProfDp.MDpeRespMSACXConfWritePos Class](#chmtopic243)  [See Also](#chmbookmark829)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Data length 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y) m\_Length</p>|
# **See Also**
[MProfDp.MDpeRespMSACXConfWritePos Class](#chmtopic243)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark830"></a>Send comments on this topic to <a name="chmbookmark831"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic248"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpeRespMSACXConfWritePos Methods |
|[MProfDp.MDpeRespMSACXConfWritePos Class](#chmtopic243)  [See Also](#chmbookmark832)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpeRespMSACXConfWritePos](#chmtopic243) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpeRespMSACXConfWritePos Class](#chmtopic243)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark833"></a>Send comments on this topic to <a name="chmbookmark834"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic249"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResult Enumeration|
|[MProfDp Class](#chmtopic2)  [See Also](#chmbookmark835)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Possible Result codes of the [MProfDp](#chmtopic2) Methodes (normally generated as exception [MProfDp.CMProfDpException](#chmtopic31)) 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **enum class** MDpResult|
# **Members**

||**Member name**|**Description**|
| :- | :- | :- |
||**MDP\_NORESULT**|No result pending |
||**MDP\_INCOMPLETE**|Background operation initiated: use MDPGetDpResult() for answer. (internal use only) |
||**MDP\_BAD\_LENGTH**|Data length incorrect |
||**MDP\_CFG\_AND\_PRM\_ERROR**|Configuration and parameter error on startup |
||**MDP\_PRM\_ERROR**|Parameter error on startup |
||**MDP\_CFG\_ERROR**|Configuration error on startup |
||**MDP\_ILLEGAL\_CONFIG**|Illegal PROFIBUS configuration |
||**MDP\_SLAVE\_NOT\_FOUND**|Slave not found |
||**MDP\_SLAVE\_NOT\_OPEN**|Slave is not opened |
||**MDP\_SLAVE\_OPEN**|Slave is already open |
||**MDP\_SAP\_OPEN\_FAILED**|PROFIBUS SAP opening failed |
||**MDP\_ILL\_ADDRESS**|Illegal DP slave address |
||**MDP\_CONVERTER\_FAILED**|PROFIBUS converter not found, failed or bad type |
||**MDP\_OUT\_OF\_MEMORY**|Out of memory |
||**MDP\_NO\_THREAD\_ENABLED**|Error, background thread is not enabled: function disabled (internal use only) |
||**MDP\_THREAD\_ENABLED**|Error, background thread enabled: function disabled (internal use only) |
||**MDP\_NOT\_OPEN**|FDL not opened |
||**MDP\_FDL\_LOAD\_FAILED**|Unable to load FDL library |
||**MDP\_OPEN\_FAILED**|Device (FDL) opening failed |
||**MDP\_CALLED\_TWICE**|DP function have been called twice or aquire of mutex failed |
||**MDP\_GENERIC\_ERROR**|Generic error |
||**MDP\_NO\_ERROR**|No error |
# **See Also**
[ProfDpClass Namespace](#chmtopic1)

[ProfDpClass.MProfDp](#chmtopic2)

[ProfDpClass.MProfDp.CMProfDpException](#chmtopic31)

!

<a name="chmbookmark836"></a>Send comments on this topic to <a name="chmbookmark837"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic250"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultBase Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic251)  [See Also](#chmbookmark838)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Base class for PROFIBUS DP result data, received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpResultBase|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `**ProfDpClass.MProfDp.MDpResultBase**
`    `[ProfDpClass.MProfDp.MDpResultChangeAddress](#chmtopic257)
`    `[ProfDpClass.MProfDp.MDpResultCloseSlave](#chmtopic262)
`    `[ProfDpClass.MProfDp.MDpResultGetCfg](#chmtopic267)
`    `[ProfDpClass.MProfDp.MDpResultIdent](#chmtopic273)
`    `[ProfDpClass.MProfDp.MDpResultOpenSlave](#chmtopic279)
`    `[ProfDpClass.MProfDp.MDpResultSendPrm](#chmtopic284)
# **See Also**
[MProfDp.MDpResultBase Members](#chmtopic251)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22)

!

<a name="chmbookmark839"></a>Send comments on this topic to <a name="chmbookmark840"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic251"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultBase Members|
|[MProfDp.MDpResultBase Class](#chmtopic250)  [Constructors](#chmbookmark841)  [Methods](#chmbookmark842)  [Fields](#chmbookmark843)  [See Also](#chmbookmark844)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpResultBase](#chmtopic250) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpResultBase](#chmtopic252)|Sets the base parameters for the class |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|ID code of operation, returned from request function. |
|!|[m_ResultCode](#chmtopic255)|Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. |
# **See Also**
[MProfDp.MDpResultBase Class](#chmtopic250)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark845"></a>Send comments on this topic to <a name="chmbookmark846"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic252"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultBase Constructor |
|[MProfDp.MDpResultBase Class](#chmtopic250)  [See Also](#chmbookmark847)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Sets the base parameters for the class 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**protected**:</p><p>MDpResultBase(</p><p>`	`[int](http://msdn2.microsoft.com/en-us/library/td2s409d) *ID*, </p><p>`	`[MProfDp.MDpResult](#chmtopic249) *ResultCode*</p><p>)</p>|
#### **Parameters**
*ID*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)
ID code of acyclic operation

*ResultCode*

Type: [ProfDpClass.MProfDp.MDpResult](#chmtopic249)
Error result code of operation
# **See Also**
[MProfDp.MDpResultBase Class](#chmtopic250)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark848"></a>Send comments on this topic to <a name="chmbookmark849"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic253"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultBase Fields|
|[MProfDp.MDpResultBase Class](#chmtopic250)  [See Also](#chmbookmark850)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultBase](#chmtopic250) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|ID code of operation, returned from request function. |
|!|[m_ResultCode](#chmtopic255)|Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. |
# **See Also**
[MProfDp.MDpResultBase Class](#chmtopic250)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark851"></a>Send comments on this topic to <a name="chmbookmark852"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic254"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultBase.m\_ID Field|
|[MProfDp.MDpResultBase Class](#chmtopic250)  [See Also](#chmbookmark853)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
ID code of operation, returned from request function. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[int](http://msdn2.microsoft.com/en-us/library/td2s409d) m\_ID</p>|
# **See Also**
[MProfDp.MDpResultBase Class](#chmtopic250)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark854"></a>Send comments on this topic to <a name="chmbookmark855"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic255"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultBase.m\_ResultCode Field|
|[MProfDp.MDpResultBase Class](#chmtopic250)  [See Also](#chmbookmark856)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[MProfDp.MDpResult](#chmtopic249) m\_ResultCode</p>|
# **See Also**
[MProfDp.MDpResultBase Class](#chmtopic250)

[ProfDpClass Namespace](#chmtopic1)

[ProfDpClass.MProfDp.MDpResult](#chmtopic249)

!

<a name="chmbookmark857"></a>Send comments on this topic to <a name="chmbookmark858"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic256"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultBase Methods |
|[MProfDp.MDpResultBase Class](#chmtopic250)  [See Also](#chmbookmark859)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultBase](#chmtopic250) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpResultBase Class](#chmtopic250)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark860"></a>Send comments on this topic to <a name="chmbookmark861"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic257"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultChangeAddress Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic258)  [See Also](#chmbookmark862)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class for result data of [MDPChangeAddress(Byte, Byte, Int16)](#chmtopic9), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpResultChangeAddress : **public** [MProfDp.MDpResultBase](#chmtopic250)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpResultBase](#chmtopic250)
`    `**ProfDpClass.MProfDp.MDpResultChangeAddress**
# **See Also**
[MProfDp.MDpResultChangeAddress Members](#chmtopic258)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPChangeAddress(Byte, Byte, Int16)](#chmtopic9)

[MProfDp.MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22)

!

<a name="chmbookmark863"></a>Send comments on this topic to <a name="chmbookmark864"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic258"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultChangeAddress Members|
|[MProfDp.MDpResultChangeAddress Class](#chmtopic257)  [Constructors](#chmbookmark865)  [Methods](#chmbookmark866)  [Fields](#chmbookmark867)  [See Also](#chmbookmark868)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpResultChangeAddress](#chmtopic257) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpResultChangeAddress](#chmtopic259)|Sets the base parameters for the class |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultChangeAddress Class](#chmtopic257)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark869"></a>Send comments on this topic to <a name="chmbookmark870"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic259"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultChangeAddress Constructor |
|[MProfDp.MDpResultChangeAddress Class](#chmtopic257)  [See Also](#chmbookmark871)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Sets the base parameters for the class 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpResultChangeAddress(</p><p>`	`[int](http://msdn2.microsoft.com/en-us/library/td2s409d) *ID*, </p><p>`	`[MProfDp.MDpResult](#chmtopic249) *ResultCode*</p><p>)</p>|
#### **Parameters**
*ID*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)
ID code of acyclic operation

*ResultCode*

Type: [ProfDpClass.MProfDp.MDpResult](#chmtopic249)
Error result code of operation
# **See Also**
[MProfDp.MDpResultChangeAddress Class](#chmtopic257)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark872"></a>Send comments on this topic to <a name="chmbookmark873"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic260"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultChangeAddress Fields|
|[MProfDp.MDpResultChangeAddress Class](#chmtopic257)  [See Also](#chmbookmark874)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultChangeAddress](#chmtopic257) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultChangeAddress Class](#chmtopic257)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark875"></a>Send comments on this topic to <a name="chmbookmark876"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic261"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultChangeAddress Methods |
|[MProfDp.MDpResultChangeAddress Class](#chmtopic257)  [See Also](#chmbookmark877)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultChangeAddress](#chmtopic257) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpResultChangeAddress Class](#chmtopic257)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark878"></a>Send comments on this topic to <a name="chmbookmark879"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic262"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultCloseSlave Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic263)  [See Also](#chmbookmark880)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class for result data of [MDPCloseSlave(Byte, Int16)](#chmtopic11), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpResultCloseSlave : **public** [MProfDp.MDpResultBase](#chmtopic250)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpResultBase](#chmtopic250)
`    `**ProfDpClass.MProfDp.MDpResultCloseSlave**
# **See Also**
[MProfDp.MDpResultCloseSlave Members](#chmtopic263)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPCloseSlave(Byte, Int16)](#chmtopic11)

[MProfDp.MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22)

!

<a name="chmbookmark881"></a>Send comments on this topic to <a name="chmbookmark882"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic263"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultCloseSlave Members|
|[MProfDp.MDpResultCloseSlave Class](#chmtopic262)  [Constructors](#chmbookmark883)  [Methods](#chmbookmark884)  [Fields](#chmbookmark885)  [See Also](#chmbookmark886)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpResultCloseSlave](#chmtopic262) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpResultCloseSlave](#chmtopic264)|Sets the base parameters for the class |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultCloseSlave Class](#chmtopic262)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark887"></a>Send comments on this topic to <a name="chmbookmark888"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic264"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultCloseSlave Constructor |
|[MProfDp.MDpResultCloseSlave Class](#chmtopic262)  [See Also](#chmbookmark889)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Sets the base parameters for the class 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpResultCloseSlave(</p><p>`	`[int](http://msdn2.microsoft.com/en-us/library/td2s409d) *ID*, </p><p>`	`[MProfDp.MDpResult](#chmtopic249) *ResultCode*</p><p>)</p>|
#### **Parameters**
*ID*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)
ID code of acyclic operation

*ResultCode*

Type: [ProfDpClass.MProfDp.MDpResult](#chmtopic249)
Error result code of operation
# **See Also**
[MProfDp.MDpResultCloseSlave Class](#chmtopic262)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark890"></a>Send comments on this topic to <a name="chmbookmark891"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic265"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultCloseSlave Fields|
|[MProfDp.MDpResultCloseSlave Class](#chmtopic262)  [See Also](#chmbookmark892)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultCloseSlave](#chmtopic262) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultCloseSlave Class](#chmtopic262)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark893"></a>Send comments on this topic to <a name="chmbookmark894"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic266"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultCloseSlave Methods |
|[MProfDp.MDpResultCloseSlave Class](#chmtopic262)  [See Also](#chmbookmark895)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultCloseSlave](#chmtopic262) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpResultCloseSlave Class](#chmtopic262)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark896"></a>Send comments on this topic to <a name="chmbookmark897"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic267"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultGetCfg Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic268)  [See Also](#chmbookmark898)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class for result data of [MDPGetCfg(Byte, Int16)](#chmtopic19), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpResultGetCfg : **public** [MProfDp.MDpResultBase](#chmtopic250)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpResultBase](#chmtopic250)
`    `**ProfDpClass.MProfDp.MDpResultGetCfg**
# **See Also**
[MProfDp.MDpResultGetCfg Members](#chmtopic268)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPGetCfg(Byte, Int16)](#chmtopic19)

[MProfDp.MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22)

!

<a name="chmbookmark899"></a>Send comments on this topic to <a name="chmbookmark900"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic268"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultGetCfg Members|
|[MProfDp.MDpResultGetCfg Class](#chmtopic267)  [Constructors](#chmbookmark901)  [Methods](#chmbookmark902)  [Fields](#chmbookmark903)  [See Also](#chmbookmark904)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpResultGetCfg](#chmtopic267) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpResultGetCfg](#chmtopic269)|Sets the base parameters for the class |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_Config](#chmtopic271)|result configuration |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultGetCfg Class](#chmtopic267)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark905"></a>Send comments on this topic to <a name="chmbookmark906"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic269"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultGetCfg Constructor |
|[MProfDp.MDpResultGetCfg Class](#chmtopic267)  [See Also](#chmbookmark907)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Sets the base parameters for the class 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpResultGetCfg(</p><p>`	`[int](http://msdn2.microsoft.com/en-us/library/td2s409d) *ID*, </p><p>`	`[MProfDp.MDpResult](#chmtopic249) *ResultCode*</p><p>)</p>|
#### **Parameters**
*ID*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)
ID code of acyclic operation

*ResultCode*

Type: [ProfDpClass.MProfDp.MDpResult](#chmtopic249)
Error result code of operation
# **See Also**
[MProfDp.MDpResultGetCfg Class](#chmtopic267)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark908"></a>Send comments on this topic to <a name="chmbookmark909"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic270"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultGetCfg Fields|
|[MProfDp.MDpResultGetCfg Class](#chmtopic267)  [See Also](#chmbookmark910)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultGetCfg](#chmtopic267) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_Config](#chmtopic271)|result configuration |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultGetCfg Class](#chmtopic267)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark911"></a>Send comments on this topic to <a name="chmbookmark912"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic271"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultGetCfg.m\_Config Field|
|[MProfDp.MDpResultGetCfg Class](#chmtopic267)  [See Also](#chmbookmark913)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
result configuration 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>**array**<[unsigned char](http://msdn2.microsoft.com/en-us/library/yyb1w04y)>^ m\_Config</p>|
# **See Also**
[MProfDp.MDpResultGetCfg Class](#chmtopic267)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark914"></a>Send comments on this topic to <a name="chmbookmark915"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic272"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultGetCfg Methods |
|[MProfDp.MDpResultGetCfg Class](#chmtopic267)  [See Also](#chmbookmark916)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultGetCfg](#chmtopic267) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpResultGetCfg Class](#chmtopic267)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark917"></a>Send comments on this topic to <a name="chmbookmark918"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic273"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultIdent Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic274)  [See Also](#chmbookmark919)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class for result data of [MDPIdentifySlave(Byte, Boolean, Int16)](#chmtopic20), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpResultIdent : **public** [MProfDp.MDpResultBase](#chmtopic250)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpResultBase](#chmtopic250)
`    `**ProfDpClass.MProfDp.MDpResultIdent**
# **See Also**
[MProfDp.MDpResultIdent Members](#chmtopic274)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPIdentifySlave(Byte, Boolean, Int16)](#chmtopic20)

[MProfDp.MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22)

!

<a name="chmbookmark920"></a>Send comments on this topic to <a name="chmbookmark921"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic274"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultIdent Members|
|[MProfDp.MDpResultIdent Class](#chmtopic273)  [Constructors](#chmbookmark922)  [Methods](#chmbookmark923)  [Fields](#chmbookmark924)  [See Also](#chmbookmark925)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpResultIdent](#chmtopic273) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpResultIdent](#chmtopic275)|Sets the base parameters for the class |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_IdentNumber](#chmtopic277)|Result ident number |
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultIdent Class](#chmtopic273)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark926"></a>Send comments on this topic to <a name="chmbookmark927"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic275"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultIdent Constructor |
|[MProfDp.MDpResultIdent Class](#chmtopic273)  [See Also](#chmbookmark928)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Sets the base parameters for the class 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpResultIdent(</p><p>`	`[int](http://msdn2.microsoft.com/en-us/library/td2s409d) *ID*, </p><p>`	`[MProfDp.MDpResult](#chmtopic249) *ResultCode*</p><p>)</p>|
#### **Parameters**
*ID*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)
ID code of acyclic operation

*ResultCode*

Type: [ProfDpClass.MProfDp.MDpResult](#chmtopic249)
Error result code of operation
# **See Also**
[MProfDp.MDpResultIdent Class](#chmtopic273)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark929"></a>Send comments on this topic to <a name="chmbookmark930"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic276"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultIdent Fields|
|[MProfDp.MDpResultIdent Class](#chmtopic273)  [See Also](#chmbookmark931)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultIdent](#chmtopic273) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_IdentNumber](#chmtopic277)|Result ident number |
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultIdent Class](#chmtopic273)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark932"></a>Send comments on this topic to <a name="chmbookmark933"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic277"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultIdent.m\_IdentNumber Field|
|[MProfDp.MDpResultIdent Class](#chmtopic273)  [See Also](#chmbookmark934)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Result ident number 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>[short](http://msdn2.microsoft.com/en-us/library/e07e6fds) m\_IdentNumber</p>|
# **See Also**
[MProfDp.MDpResultIdent Class](#chmtopic273)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark935"></a>Send comments on this topic to <a name="chmbookmark936"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic278"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultIdent Methods |
|[MProfDp.MDpResultIdent Class](#chmtopic273)  [See Also](#chmbookmark937)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultIdent](#chmtopic273) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpResultIdent Class](#chmtopic273)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark938"></a>Send comments on this topic to <a name="chmbookmark939"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic279"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultOpenSlave Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic280)  [See Also](#chmbookmark940)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class for result data of [MDPOpenSlave(Byte, MProfDp.MDpData, Int32, Int16)](#chmtopic21), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpResultOpenSlave : **public** [MProfDp.MDpResultBase](#chmtopic250)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpResultBase](#chmtopic250)
`    `**ProfDpClass.MProfDp.MDpResultOpenSlave**
# **See Also**
[MProfDp.MDpResultOpenSlave Members](#chmtopic280)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPOpenSlave(Byte, MProfDp.MDpData, Int32, Int16)](#chmtopic21)

[MProfDp.MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22)

!

<a name="chmbookmark941"></a>Send comments on this topic to <a name="chmbookmark942"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic280"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultOpenSlave Members|
|[MProfDp.MDpResultOpenSlave Class](#chmtopic279)  [Constructors](#chmbookmark943)  [Methods](#chmbookmark944)  [Fields](#chmbookmark945)  [See Also](#chmbookmark946)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpResultOpenSlave](#chmtopic279) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpResultOpenSlave](#chmtopic281)|Sets the base parameters for the class |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultOpenSlave Class](#chmtopic279)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark947"></a>Send comments on this topic to <a name="chmbookmark948"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic281"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultOpenSlave Constructor |
|[MProfDp.MDpResultOpenSlave Class](#chmtopic279)  [See Also](#chmbookmark949)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Sets the base parameters for the class 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpResultOpenSlave(</p><p>`	`[int](http://msdn2.microsoft.com/en-us/library/td2s409d) *ID*, </p><p>`	`[MProfDp.MDpResult](#chmtopic249) *ResultCode*</p><p>)</p>|
#### **Parameters**
*ID*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)
ID code of acyclic operation

*ResultCode*

Type: [ProfDpClass.MProfDp.MDpResult](#chmtopic249)
Error result code of operation
# **See Also**
[MProfDp.MDpResultOpenSlave Class](#chmtopic279)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark950"></a>Send comments on this topic to <a name="chmbookmark951"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic282"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultOpenSlave Fields|
|[MProfDp.MDpResultOpenSlave Class](#chmtopic279)  [See Also](#chmbookmark952)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultOpenSlave](#chmtopic279) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultOpenSlave Class](#chmtopic279)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark953"></a>Send comments on this topic to <a name="chmbookmark954"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic283"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultOpenSlave Methods |
|[MProfDp.MDpResultOpenSlave Class](#chmtopic279)  [See Also](#chmbookmark955)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultOpenSlave](#chmtopic279) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpResultOpenSlave Class](#chmtopic279)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark956"></a>Send comments on this topic to <a name="chmbookmark957"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic284"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultSendPrm Class|
|[MProfDp Class](#chmtopic2)  [Members](#chmtopic285)  [See Also](#chmbookmark958)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class for result data of [MDPSendPrm(Byte, Byte\[\], Byte\[\], Int16)](#chmtopic24), received with [MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22). 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|**public** **ref class** MDpResultSendPrm : **public** [MProfDp.MDpResultBase](#chmtopic250)|
# **Inheritance Hierarchy**
[System.Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b)
`  `[ProfDpClass.MProfDp.MDpResultBase](#chmtopic250)
`    `**ProfDpClass.MProfDp.MDpResultSendPrm**
# **See Also**
[MProfDp.MDpResultSendPrm Members](#chmtopic285)

[ProfDpClass Namespace](#chmtopic1)

[MProfDp.MDPSendPrm(Byte, Byte\[\], Byte\[\], Int16)](#chmtopic24)

[MProfDp.MDPReadResult(MProfDp.MDpResultBase)](#chmtopic22)

!

<a name="chmbookmark959"></a>Send comments on this topic to <a name="chmbookmark960"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic285"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultSendPrm Members|
|[MProfDp.MDpResultSendPrm Class](#chmtopic284)  [Constructors](#chmbookmark961)  [Methods](#chmbookmark962)  [Fields](#chmbookmark963)  [See Also](#chmbookmark964)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Class that implements a PROFIBUS Class 1 and 2 Master. 

The [MProfDp.MDpResultSendPrm](#chmtopic284) type exposes the following members.
# **Constructors**

|**  |**Name**|**Description**|
| :- | :- | :- |
| |[MProfDp.MDpResultSendPrm](#chmtopic286)|Sets the base parameters for the class |
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultSendPrm Class](#chmtopic284)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark965"></a>Send comments on this topic to <a name="chmbookmark966"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic286"></a>  |
| :- |



|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultSendPrm Constructor |
|[MProfDp.MDpResultSendPrm Class](#chmtopic284)  [See Also](#chmbookmark967)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
Sets the base parameters for the class 

**Namespace:**  [ProfDpClass](#chmtopic1)
**Assembly:**  ProfDpClass (in ProfDpClass.dll) Version: 1.0.3345.23589
# **Syntax**

|**Visual C++**|
| :- |
|<p>**public**:</p><p>MDpResultSendPrm(</p><p>`	`[int](http://msdn2.microsoft.com/en-us/library/td2s409d) *ID*, </p><p>`	`[MProfDp.MDpResult](#chmtopic249) *ResultCode*</p><p>)</p>|
#### **Parameters**
*ID*

Type: [System.Int32](http://msdn2.microsoft.com/en-us/library/td2s409d)
ID code of acyclic operation

*ResultCode*

Type: [ProfDpClass.MProfDp.MDpResult](#chmtopic249)
Error result code of operation
# **See Also**
[MProfDp.MDpResultSendPrm Class](#chmtopic284)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark968"></a>Send comments on this topic to <a name="chmbookmark969"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic287"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultSendPrm Fields|
|[MProfDp.MDpResultSendPrm Class](#chmtopic284)  [See Also](#chmbookmark970)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultSendPrm](#chmtopic284) type exposes the following members.
# **Fields**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[m_ID](#chmtopic254)|<p>ID code of operation, returned from request function. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
|!|[m_ResultCode](#chmtopic255)|<p>Result error code of operation. For possible values see [MProfDp.MDpResult](#chmtopic249). Additional data is only valid if MDP\_NO\_ERROR returns. </p><p>(Inherited from [MProfDp.MDpResultBase](#chmtopic250).)</p>|
# **See Also**
[MProfDp.MDpResultSendPrm Class](#chmtopic284)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark971"></a>Send comments on this topic to <a name="chmbookmark972"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

|<a name="chmtopic288"></a>      ![ref47] |
| :- |





|ProfDpClass - PROFIBUS Master Class1+2 Communication Class|
| :- |
|MProfDp.MDpResultSendPrm Methods |
|[MProfDp.MDpResultSendPrm Class](#chmtopic284)  [See Also](#chmbookmark973)  [Send Feedback ](javascript:SubmitFeedback\('info@bihl-wiedemann.com','ProfDpClass - PROFIBUS Master Class1+2 Communication Class','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback'\);)|

||
| :- |
The [MProfDp.MDpResultSendPrm](#chmtopic284) type exposes the following members.
# **Methods**

|**  |**Name**|**Description**|
| :- | :- | :- |
|!|[Equals](http://msdn2.microsoft.com/en-us/library/bsc2ak47)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[Finalize](http://msdn2.microsoft.com/en-us/library/4k87zsw7)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetHashCode](http://msdn2.microsoft.com/en-us/library/zdee4b3y)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[GetType](http://msdn2.microsoft.com/en-us/library/dfwy45w9)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[MemberwiseClone](http://msdn2.microsoft.com/en-us/library/57ctke0a)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
|!|[ToString](http://msdn2.microsoft.com/en-us/library/7bxwbwt2)|(Inherited from [Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b).)|
# **See Also**
[MProfDp.MDpResultSendPrm Class](#chmtopic284)

[ProfDpClass Namespace](#chmtopic1)

!

<a name="chmbookmark974"></a>Send comments on this topic to <a name="chmbookmark975"></a>[info@bihl-wiedemann.com](mailto:info%40bihl-wiedemann.com?Subject=ProfDpClass - PROFIBUS Master Class1+2 Communication Class) 

[ref1]: sbkuwdt5.001.png
[ref2]: sbkuwdt5.002.png "Public class"
[ref39]: sbkuwdt5.003.png "Public delegate"
[ref42]: sbkuwdt5.004.png "Public enumeration"
[ref45]: sbkuwdt5.005.png "Footer image"
[ref47]: sbkuwdt5.006.png
[ref48]: sbkuwdt5.007.png "Public method"
[ref51]: sbkuwdt5.008.png "Protected method"
[ref74]: sbkuwdt5.009.png "Public event"
[ref145]: sbkuwdt5.010.png "Public field"
[ref146]: sbkuwdt5.011.png "Public property"
[ref148]: sbkuwdt5.012.png "Protected property"
