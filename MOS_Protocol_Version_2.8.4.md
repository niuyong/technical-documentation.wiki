# Media Object Server (MOS) Protocol 媒体对象（MOS）协议 v2.8.4

MOS Protocol version 2.8.4 
Document Revision 550
Revision Date: March 22, 2013

## Copyright Notice 版权记录

Copyright 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009, 2010, 2011. All Rights Reserved.

## License 许可证

This document is provided to You under the conditions outlined below.  These conditions are designed to guarantee the integrity of the MOS Protocol and to ensure the compatibility of solutions implementing the MOS Protocol.  Use or implementation of the MOS Protocol as described herein, may only occur if You agree to these conditions.  Failure to follow these conditions shall void this license.  “You” shall mean you as an individual, or, where appropriate, the company or other entity on whose behalf you are using this document, and includes any entity which controls, is controlled by, or is under common control with You. 

本文件是在以下条件下提供给您的。这些条件旨在保证MOS协议的完整性，并确保实现MOS协议的解决方案的兼容性。只有在您同意这些条件的情况下，才可以使用或实现此处所述的MOS协议。不遵守这些条件，本许可证将作废。“您”系指您个人，或在适当情况下，您代表其使用本文件的公司或其他实体，并包括控制您、受您控制或与您共同控制的任何实体。

You must agree to the following in order to use the MOS Protocol:

为了使用MOS协议，您必须同意以下内容:

1.You must use and implement all messages defined by the MOS protocol MOS 2.8.4 Profiles  listed below per the profiles supported by your device.

您必须使用和实现MOS协议MOS 2.8.4配置文件定义的所有消息，下面列出的每个设备支持的配置文件。

2.You may not modify message names, order of defined tags within a message, tag structure, defined values, standards and constants.

您不能修改消息名称、消息中定义的标记的顺序、标记结构、定义的值、标准和常量。

3.You may not process messages in a means that is dependent on non-standard messages, tags or structures.

您不能以依赖于非标准消息、标签或结构的方式处理消息。

4.You may add additional tags to messages, but the modified messages must contain the defined minimum required tags for each message, in the order defined by this document.

您可以向消息添加额外的标记，但修改后的消息必须按照本文档定义的顺序包含为每条消息定义的最小所需标记。

5.Implementations of the MOS Protocol following the above guidelines may claim to be “MOS Compatible” or “MOS v2.8.4 Compatible”

遵循上述准则的MOS协议实现可以声称“MOSCompatible”或“MOS v2.8.4 Compatible”。

6.If You add additional tags, it is strongly recommended these be included and encapsulated only within the provided ```<mosExternalMetadata>``` structure and not inserted into the pre-defined body of the message.

如果您添加了额外的标记，强烈建议只在提供的```<mosExternalMetadata>```结构中包含和封装这些标记，而不要插入到预定义的消息体中。

7.You are not allowed to make representations of MOS Compatibility unless you have followed these guidelines.

除非您遵循了这些指导方针，否则不允许对MOS兼容性进行表示。

## Abstract 摘要

MOS is a ten year old, evolving protocol for communications between Newsroom Computer Systems (NCS) and Media Object Servers (MOS) such as Video Servers, Audio Servers, Still Stores, Character Generators, Automation Servers, and Prompters.  The MOS Protocol development is supported through cooperative collaboration among equipment vendors, software vendors and end users.

MOS是一个已有十年历史的不断发展的协议，用于新闻编辑室计算机系统(NCS)和媒体对象服务器(MOS)之间的通信，如视频服务器、音频服务器、静态存储、字符生成器、自动化服务器和提示器。MOS协议的开发是通过设备供应商、软件供应商和终端用户之间的协作来支持的。

## Status of this document 本文档的状态

This document reflects changes to the MOS protocol discussed during the MOS meetings at NAB 2008, IBC 2008, and IBC NAB 2009 and is referred to as MOS v2.8.4.  This is the final draft.  Changes are summarized here.

本文档反映了在NAB 2008、IBC 2008和IBC NAB 2009的MOS会议上讨论的MOS协议的变化，被称为MOS v2.8.4。这是最终稿。这里总结了变化。

How to use this document
The document contains bookmarks and hyperlinks.  The Table of Contents and other areas contain underlined phrases.  Depending on the viewer application used, clicking or double clicking on underlined links will take the viewer to the relevant portion of the document.

如何使用本文档
文档包含书签和超链接。目录和其他区域包含下划线短语。根据所使用的查看器应用程序，单击或双击带下划线的链接将使查看器转到文档的相关部分。

Please make special note of the Profiles section which provides context for the use of command messages which are later defined in detail.

请特别注意Profiles部分，它提供了使用命令消息的上下文，稍后将详细定义这些命令消息。

Examples of each MOS message and data structure are included.  These messages may be used for testing.  Developers are encouraged to cut these messages from the document, change the value of ID tags as appropriate, and paste the modified messages into validation tools.  Other than these example messages, validation tools are not provided by the MOS Group.

包括每个MOS消息和数据结构的示例。这些消息可以用于测试。鼓励开发人员从文档中删除这些消息，适当地更改ID标记的值，并将修改后的消息粘贴到验证工具中。除了这些示例消息之外，MOS组不提供验证工具。

# Media Object Server Protocol 媒体对象服务协议 v2.8.4
## Table of Contents 目录

---

[TOC]

---

# 1. Introduction 介绍

This document is a working draft of MOS 2.8.4.  The following changes have been made to this document:

本文档是MOS 2.8.4的工作草案。文档的修改内容如下:

- objTB examples and explanation have been made clearer by using the specific time base codes for NTSC.  Previous versions of MOS used the objTB of 30 for NTSC time base this would result in a objTB of 60 for NTSC.  MOS 2.8.4 uses the exact time base value of 29.97 for NTSC this results in NTSC having a objTB of 59.94.

通过使用NTSC的具体时基代码，示例和解释变得更加清晰。以前的MOS版本使用30作为NTSC时基，这将导致NTSC的objTB为60。MOS 2.8.4为NTSC使用了精确的时间基值29.97，这导致NTSC的objTB为59.94。

- The listMachInfo message has been modified to allow a device to define itself as a NCS or a MOS.  Additionally, the message requires the definition of supported MOS Profiles.

listMachInfo消息已经修改，允许设备将自己定义为NCS或MOS。此外，该消息还要求定义所支持的MOS描述文件。

- ncsReqStoryAction is a new method for ActiveX Plug-Ins to create, edit, or replace stories on a NCS 

ncsReqStoryAction是ActiveX插件在NCS上创建、编辑或替换故事的一种新方法

- roReqStoryAction has been modified to give the MOS the ability to MOVE story(s) and CREATE more than one story.

roReqStoryAction已经被修改，使MOS能够移动故事并创建多个故事。
- MOS 2.8.4 XSD section was added. 
- Fixed a number of typos and added hyperlinks where necessary to improve this document’s readability.

修正了一些拼写错误，并在必要的地方添加了超链接以提高文档的可读性。

- The attribute techDescription was previously defined as not being required, this has been corrected.  techDescription is a required attribute of objPath and objProxyPaths. 

属性techDescription之前被定义为不需要的，这已经被纠正。techDescription是objPath和objproxypath的必需属性。

- objMetadataPath has been added to the objPaths structure.  objMetadataPath is a path that resolves to the MOS object xml file.

objMetadataPath已经添加到objPaths结构中。objMetadataPath是一个解析为MOS对象xml文件的路径。

- Updated definitions for mosItemReplace and MOS Object “UPDATED” messages 

更新了mosItemReplace和MOS对象“Updated”消息的定义

A reminder:  MOS Protocol v2.8.4 compatible equipment will ignore, without error, any unknown tags in a message, so long as the message or structure contains properly formatted XML content and the minimum subset of required MOS tags for that message or structure. 

提示:只要消息或结构包含正确格式化的XML内容和该消息或结构所需的MOS标记的最小子集，那么MOS协议v2.8.4兼容的设备将会忽略消息中的任何未知标记，而不会出错。

# 2. MOS Profiles MOS概要

The purpose of these profiles is to define basic levels of functionality enabled by the MOS Protocol v2.8.4.

这些描述文件的目的是定义MOS协议v2.8.4所启用的基本功能级别。

There are seven Profiles defined:

这里定义了7个概要：
 
- Profile 0 – Basic Communications
- Profile 1 – Basic Object Based Workflow
- Profile 2 – Basic Running Order/Content List Workflow
- Profile 3 – Advanced Object Based Workflow
- Profile 4 – Advanced  RO/Content List Workflow
- Profile 5 – Item Control
- Profile 6 – MOS Redirection
- Profile 7 – MOS RO/Content List Modification

The purpose of MOS Profiles is to describe minimum levels of functionality and support.  Vendors are encouraged to derive more complex levels of functionality from any Profile so long as support is maintained for the basic profile and MOS syntax and transport rules are not compromised.

MOS概要的目的是描述功能和支持的最低级别。只要对基本概要文件和MOS语法和传输规则的支持不受影响，就鼓励供应商从任何概要文件中派生更复杂的功能级别。

Vendors wishing to claim MOS compatibility must fully support, at a minimum, Profile 0 and at least one other Profile.

希望声称MOS兼容性的供应商必须完全支持至少Profile 0和至少一个其他Profile。

When claiming MOS compatibility or using the MOS Logo, vendors must clearly state which of the seven profiles they support.  For instance “MOS Compatible – Profiles 0,1,2,3,4,5,6,7”

当声称MOS兼容性或使用MOS标志时，供应商必须清楚地说明他们支持7种配置文件中的哪一种。例如“MOS兼容-配置文件0,1,2,3,4,5,6,7”

In order to claim support for a specific profile the vendor must fully implement all messages in the manner specified by the profile.  In addition, the vendor must fully implement and support the workflow described by the profile.

为了声明对特定概要文件的支持，供应商必须以概要文件指定的方式完全实现所有消息。此外，供应商必须完全实现并支持概要文件所描述的工作流。

If a vendor does not state profile support, or does not support all messages and functionality described by a profile, or does not support at least two profiles, one of them being Profile 0, they cannot claim MOS compatibility.

如果供应商没有声明profile支持，或者不支持profile描述的所有消息和功能，或者不支持至少两个profile(其中一个是profile 0)，他们就不能声称MOS兼容性。

Optional functionality is clearly identified with the word “Optional” or with the phrase “Recommended Work Practice” in bold, followed with optional information in italics.

可选功能用“可选”一词或用粗体表示的“推荐工作实践”来明确标识，后面用斜体表示的可选信息。

All other functionality is required.

所有其他功能都是必须的。

## 2.1 Profile 0 – Basic Communication 概要0-基本通信

This Profile enables basic MOS XML message exchange and discovery between applications and machines using TCP/IP sockets.

该配置文件允许使用TCP/IP套接字在应用程序和机器之间进行基本的MOS XML消息交换和发现。

### Messages required for support of Profile 0: 支持概要0所需要的消息：

- heartbeat
- reqMachInfo
- listMachInfo
 
### General Work Flow for Profile 0 概要0的一般工作流程

- Establish communication to another MOS device

建立到另一个MOS设备的通信

- Send a ```<heartbeat>``` message to another application and receive a ```<heartbeat>``` message in response

发送一个```<heartbeat>```消息到另一个应用程序，并接收一个```<heartbeat>```消息作为响应

- Send a ```<reqMachInfo>``` message to another application and receive a ```<listMachInfo>``` message in response.

发送一个```<reqMachInfo>```消息到另一个应用程序，并接收一个```<listMachInfo>```消息作为响应。

### Implementation Notes 实现注意事项

This Profile encompasses the most basic requirements and functions to support MOS Protocol message transfer.  The three basic messages included in this profile, ```<heartbeat>```, ```<reqMachInfo>``` and ```<listMachInfo>``` can be exchanged between any MOS v2.8.4 compliant devices

该配置文件包含了支持MOS协议消息传输的最基本需求和功能。这个概要文件中包含的三个基本消息```<heartbeat>```、```<reqMachInfo>```和```<listMachInfo>```可以在任何符合MOS v2.8.4的设备之间交换

### Profile 0 required MOS message support 概要0需要MOS消息支持

**heartbeat**

The heartbeat message is designed to allow one application to confirm to another that it is still alive and communications between the two machines is viable.

心跳消息的设计目的是允许一个应用程序向另一个应用程序确认它仍然活跃，并且两台计算机之间的通信是可行的。

An application will respond to a heartbeat message with another heartbeat message.  However, care should be taken in implementation of this message to avoid an endless looping condition on response.

应用程序将用另一条心跳消息响应一条心跳消息。但是，在实现此消息时应该小心，以避免在响应时出现无休止的循环条件。

**Recommended Work Practice:**  It is useful for a MOS Protocol enabled application to be aware of the three levels of connectivity which are required for MOS message exchange:

**推荐工作实践:** 对于启用MOS协议的应用程序来说，了解MOS消息交换所需的三个级别的连接是很有用的:
 
1)Network Connectivity:  You must be able to “Ping” the remote machine hosting the application with which you wish to communicate.

网络连接:您必须能够“Ping”承载您希望与之通信的应用程序的远程机器。

2)Socket Connectivity:  You must be able to establish a socket connection with the remote application

套接字连接:您必须能够与远程应用程序建立套接字连接

3)Application Response:  You must be able to receive a ```<heartbeat>``` message in response to the ```<heartbeat>``` message you have transmitted.

应用程序响应:您必须能够接收```<heartbeat>```消息来响应您已传输的```<heartbeat>```消息。

If you can send a ```<heartbeat>``` message and receive a ```<heartbeat>``` message in response you have verified the continuity at all three levels.

如果您可以发送一个```<heartbeat>```消息并接收一个```<heartbeat>```消息作为响应，那么您已经验证了所有三个级别上的连续性。

Each heartbeat message contains a time stamp.  This gives each application the opportunity to synchronize time of day, with a relatively low degree of precision, and to be aware of the other machine’s local offset from GMT.

每条心跳消息都包含一个时间戳。这使每个应用程序都有机会以相对较低的精度同步一天中的时间，并了解其他机器与GMT的本地偏移。

**reqMachInfo**

This message is a request for the target machine to respond with a listMachInfo message.

该消息请求目标计算机用listMachInfo消息进行响应。

**listMachInfo**

This message allows the machine to identify itself with manufacturer, model, hardware and software revisions, and MOS profiles supported, etc.  

该消息允许机器识别自己的制造商、型号、硬件和软件版本，以及支持的MOS配置文件等。 

This message identifies which MOS Profiles the application supports, as well as the device type.  

此消息标识应用程序支持的MOS概要文件以及设备类型。

Optionally, the machine may also identify information necessary for remote devices to install and configure an associated ActiveX control.

可选地，机器还可以识别远程设备安装和配置相关ActiveX控件所需的信息。

**Recommended Work Practice:**  Applications may optionally use the information contained in this message to provide automatic or semi-automatic configuration.

**推荐工作实践:** 应用程序可以选择使用此消息中包含的信息来提供自动或半自动配置。

**General Explanation of MOS message format and construction**

**MOS消息格式和结构的一般说明**

**Identification 识别**

In practice the MOS and NCS character names are predefined in each system and IP addresses associated with each name. 

实际上，MOS和NCS字符名称是在每个系统中预定义的，IP地址与每个名称相关联。

**Encoding 编码格式**

The supported character encoding is ISO 10646 (Unicode) in UCS-2, as defined in The Unicode Standard, version 2.0. All MOS message contents are transmitted in Unicode, high-order byte first, also known as “big endian.” 

支持的字符编码是UCS-2中的iso10646 (Unicode)，如Unicode标准2.0版所定义。所有MOS消息内容都以Unicode传输，高阶字节优先，也称为“大端序”。

**MOS Message Format MOS消息格式**

The MOS Protocol is fundamentally a tagged text data stream. In versions 2.x, data fields are character delimited using Extensible Markup Language (XML™) tags defined in the MOS Data Type Definition (DTD). In MOS v1.x data fields were delimited using a proprietary format.

MOS协议基本上是一个带标签的文本数据流。在版本2中。x中，数据字段使用MOS数据类型定义(DTD)中定义的可扩展标记语言(XML™)标记进行字符分隔。在MOS v1中。X数据字段使用专有格式分隔。

**Extensible Markup Language (XML) 可扩展标记语言**

The syntax of MOS v2.8.4 is an application of XML, an international standard for describing document content structure. XML is a simple, flexible text format based on SGML (ISO 8879). XML is an abbreviated version of SGML, to make it easier for you to define your own document types, and to make it easier for developers to write programs to handle them. It omits the more complex and less-used parts of SGML, in return for the benefits of being easier to write applications, easier to understand, and more suited to delivery and interoperability over the Web.

MOS v2.8.4的语法是XML的一种应用，XML是描述文档内容结构的国际标准。XML是一种基于SGML (ISO 8879)的简单、灵活的文本格式。XML是SGML的缩写版本，它使您更容易定义自己的文档类型，并使开发人员更容易编写处理它们的程序。它省略了SGML中更复杂和较少使用的部分，以换取更容易编写应用程序、更容易理解、更适合通过Web交付和互操作性的好处。

All tags are case sensitive. All MOS messages must be well formed XML, but are not required to be valid.

所有标签都区分大小写。所有MOS消息必须是格式良好的XML，但不要求是有效的。

Each MOS message begins with the root tag (“mos”), followed by the MOS and NCS ID (“mosID” and “ncsID”), and followed by the message type. Data follows in tagged form.

每个MOS消息以根标记(“MOS”)开始，接着是MOS和NCS ID(“mosID”和“ncsID”)，然后是消息类型。数据以标记形式跟随。

Vendors are encouraged to add CR/LF and Tabs within a message to improve readability for debugging purposes. 

鼓励供应商在消息中添加CR/LF和tab，以提高调试目的的可读性。
 
**Unknown Tags 未知标签**

Should a MOS or NCS encounter an unknown message or data tag the device will ignore the tag and the data and continue to process the message. Unknown data tags will not generate an application error. The application has the option of indicating a warning. 

如果MOS或NCS遇到未知的消息或数据标签，设备将忽略标签和数据，并继续处理消息。未知数据标记不会生成应用程序错误。应用程序可以选择指示警告。

**Data Format for Object ```<description>``` field 对象<描述>字段的数据格式**
 
The value of Object ```<description>``` is restricted to plain Unicode UCS-2 text that includes Tab, CR,/LF and the optional markup for paragraphs, tabs and emphasis. Formatted text such as HTML, RTF, etc. will not be allowed in the unstructured description area. 

Object ```<description>```的值被限制为纯Unicode UCS-2文本，其中包括Tab、CR、/LF以及段落、制表符和强调的可选标记。非结构化描述区域不允许出现HTML、RTF等格式化文本。

**Languages 语言** 
The following rules apply:适用规则如下

- Data tags and meaningful constants (like UPDATE) are formatted as English 

数据标记和有意义的常量(如UPDATE)被格式化为英文

- Data Fields containing string values (like title, etc…) can contain other languages.

包含字符串值的数据字段(如标题等)可以包含其他语言。

- Data Fields containing datatime, time or number values are formatted as English and have the formats defined in the Section 6 “Field Descriptions”

包含数据时间、时间或数字值的数据字段格式化为英文，格式在第6节“字段说明”中定义。

**Numbers 数字** 

Numbers are formatted as their text equivalent, e.g.:
      The decimal number 100 is represented as text “100”.
      Hex FF55 is represented as text “0xFF55” or “xFF55”. 

数字的格式与文本相同，例如:
      十进制数字100表示为文本“100”。
      十六进制FF55表示为文本“0xFF55”或“xFF55”。

**Running Orders 运行清单** 

```
1) Running Order (Unique ID - may appear only once in the NCS and MOS)

运行顺序(唯一ID -可能只在NCS和MOS中出现一次)
   
      2) Story (Unique ID - may appear only once in the RO)

      故事(唯一ID -可能只在RO中出现一次)
      
            3) Item (Unique ID - may appear only once in a story)

            物品(唯一ID -可能在一个故事中只出现一次)
         
                  4) Object (Unique ID - may appear only once in an item)

                  对象(唯一ID -在一个项目中只能出现一次) 
```

It is assumed that all Unique ID’s (UID’s) created by one machine are respected by others.

假设一台机器创建的所有唯一ID (UID)都被其他机器所尊重。

Order of data fields within an item is significant.

项内数据字段的顺序很重要。

Items are sent in the intended order they will be played.

道具会按照预定的播放顺序发送。

Order of items is significant.

串联单的顺序很重要

Multiple Running Orders may contain the same Story.

多个运行订单可能包含相同的故事。

Running Orders may contain zero or more Stories.

正在运行的订单可能包含零个或多个故事。

Multiple stories can contain the same Object referenced by different Items.

多个故事可以包含由不同项目引用的相同对象。

Stories can contain multiple Items.

故事可以包含多个项目

Item IDs may appear only once in a Story, but can appear in other Stories.

物品id只能在一个故事中出现一次，但可以在其他故事中出现。

Objects can appear multiple times in a Story, but only one object may appear in an Item.

对象可以在Story中出现多次，但在Item中只能出现一个对象。

A Running Order Item is defined by the combination Running Order.Story.Item and contains the UID’s of the Running Order, Story and Item which together can identify a unique Item within a Running Order. Additions, deletions, and moves within the running order are referenced in this way to the Item. 

运行订单项由Running Order.Story.Item组合定义，并包含运行订单、Story和Item的UID，它们一起可以识别运行订单中的唯一项目。运行顺序内的添加、删除和移动以这种方式引用到Item。

**Definition of Object Sample Rate 对象采样率的定义**

Still Store and Character Generator media objects are defined as having 1 sample per second. They are special cases that require the NCS and MOS applications to understand they do not change every second.

静态存储和字符生成器媒体对象被定义为每秒有一个样本。它们是特殊情况，需要NCS和MOS应用程序理解它们不是每秒钟都在改变。

### Message Transport 信息传输

MOS Lower Port (10540) is defined as the default TCP/IP port on which the NCS will accept connections from MOS devices. Multiple simultaneous connections are supported. This socket is referred to as “Media Object Metadata” port in the Message Types section.

MOS下端口(10540)被定义为默认的TCP/IP端口，NCS将在此端口上接受来自MOS设备的连接。支持多个同时连接。该套接字在消息类型部分中称为“媒体对象元数据”端口。

MOS Upper Port (10541) is defined as the default TCP/IP port on which the MOS will accept connections from the NCS.  Multiple simultaneous connections are supported.  This socket is referred to as “Running Order” port in the Message Types section. 

MOS上端口(10541)被定义为MOS将接受来自NCS的连接的默认TCP/IP端口。支持多个同时连接。该套接字在消息类型部分中称为“运行顺序”端口。

MOS uses two ports bi-directionally.  Applications will simultaneously listen for messages on both ports – see Message Exchange below. 

MOS双向使用两个端口。应用程序将同时侦听两个端口上的消息—参见下面的消息交换。

NOTE:Ports 10520 and 10521 were specified as Lower and Upper Ports in previous versions of the MOS Protocol.  Beginning in version 2.5  these ports are vendor selectable but site specific.   All MOS enabled machines within a site or enterprise should communicate using the same ports.

注意:端口10520和10521在以前版本的MOS协议中被指定为下端口和上端口。从2.5版开始，这些端口可以由供应商选择，但站点特定。站点或企业中所有启用MOS的机器都应该使用相同的端口进行通信。

Because some vendors reported problems using port 10521 with Microsoft Windows NT the new port numbers used as examples are now 10540 and 10541.

由于一些供应商报告了在Microsoft Windows NT中使用端口10521时出现的问题，因此用作示例的新端口号现在是10540和10541。

For example, a NCS initiated a create running order command and the MOS' associated ACK would take place on MOS Upper Port (10541). Object updates sent from the MOS and the associated NCS ACK would take place on MOS Lower Port (10540). 

例如，一个NCS发起了一个创建运行命令，MOS的相关ACK将发生在MOS上端口(10541)上。从MOS和相关的NCS ACK发送的对象更新将发生在MOS下端口(10540)上。

### Message Exchange 信息交换

To send a MOS message from MOS to NCS or vice versa: 

将MOS消息从MOS发送到NCS，反之亦然:

1. An application will open a socket on the appropriate port to the receiving device if a socket has not already been established.

如果还没有建立套接字，应用程序将在接收设备的适当端口上打开一个套接字。

2. The application will then send the message.

然后应用程序将发送消息

3. The application will then hold the socket open and wait for an Ack message to be returned on the same socket before either dropping the socket or transmitting the next message.

然后，应用程序将保持套接字打开，并在丢弃套接字或传输下一条消息之前等待同一套接字上返回Ack消息。

4. Optionally, either device may send ```<heartbeat>``` messages at regular intervals to the other machine and wait for a response.

可选地，任何一台设备都可以定期向另一台机器发送```<heartbeat>```消息并等待响应。

**Recommended Work Practice:** It is not necessary to disconnect the socket once the ACK has been received.  It may be more efficient and require less overhead to simply leave the socket open until the next message is transmitted, even if this is not immediate.  If the socket is dropped the application should re-establish the socket before the next message is transmitted.

建议的工作方法:一旦收到ACK，就没有必要断开socket连接。简单地保持套接字打开直到传输下一条消息，即使这不是立即的消息，也可能更有效且需要更少的开销。如果套接字被丢弃，应用程序应该在下一个消息传输之前重新建立套接字。

**Important Application Note:**  When a socket is closed, either locally or remotely, care should be taken to ensure the socket is completely disconnected.  This is a 4 step process involving communication between both machines.  Socket tear down is normally taken care of at a level below application development.  However, if problems are experienced establishing a socket between machines after at least one socket connection has been established and then dropped, this may be a sign the first socket was not properly closed.  Check the status of all network connections on both machines. Indications of  “FIN_WAIT_2” or “CLOSE_WAIT” on ports used for MOS communications are a sign of a problem.

重要应用注意:在本地或远程关闭套接字时，应注意确保套接字完全断开。这是一个涉及两台机器之间通信的4步过程。套接字拆除通常在应用程序开发以下的级别进行。但是，如果在至少建立了一个套接字连接之后，在机器之间建立套接字时遇到问题，那么这可能是第一个套接字没有正确关闭的迹象。检查两台机器上所有网络连接的状态。在用于MOS通信的端口上显示“FIN_WAIT_2”或“CLOSE_WAIT”表示有问题。

Both the NCS and MOS can originate messages.  Transmitted messages require a response from the receiver before the transmitter will attempt to send the next message in the queue belonging to that specific port (either upper or lower).  Upper and lower port messages are not related so that while a machine is waiting for a response on the lower port it may continue to have a dialog on the upper port.

NCS和MOS都可以发起消息。在发送方尝试在属于该特定端口(upper或lower)的队列中发送下一条消息之前，发送方需要接收方的响应。上端口和下端口消息是不相关的，因此当一台机器在等待下端口的响应时，它可能继续在上端口上有一个对话框。

**Note:**  "Two Ports - Four Sockets"  Each pair of communicating machines uses two ports.  Each machine must be able to accept and handle messages on a minimum of two sockets per port.  Once established, socket connections do not need to be dropped and 
then re-established between messages.  Generally, the acknowledgment of a message will be sent down the same socket on which the original message was received.  However, machines should be able to handle situations in which each message arrives in a separate, discrete socket session (though this is not very efficient).

注:“两个端口-四个socket”每对通信机器使用两个端口。每台机器必须能够在每个端口至少两个套接字上接受和处理消息。套接字连接一旦建立，就不需要删除
然后在消息之间重新建立。通常，消息的确认将通过接收原始消息的同一套接字发送。但是，机器应该能够处理每条消息以独立的套接字会话到达的情况(尽管这不是很有效)。

                                                  /----Socket1
 
          Lower Port (10540)----<
 
                                                  \----Socket2
 
 
                                                   /----Socket1
 
          Upper Port (10541)----<
 
                                                   \----Socket2

**Note:**  "Multiple MOS Connections" Each machine (NCS and MOS) will be capable of establishing and maintaining connections to multiple systems of the opposite type.  e.g. An NCS will be capable of connecting to multiple Media Object Servers.  Media Object Servers will also be capable of connecting to multiple NCSs. 

**注意:**“多MOS连接”每台机器(NCS和MOS)将能够建立和维护到相反类型的多个系统的连接。例:一个NCS将能够连接到多个媒体对象服务器。媒体对象服务器也将能够连接到多个NCSs。

Message Acknowledgement 消息应答

When a message is sent by a device to a target device, that device will not send another message to the target device on the same port until it receives an acknowledgement (“ACK”) or error (“NACK”) from the target device. 

当一条消息由设备发送到目标设备时，该设备将不会在同一端口上向目标设备发送另一条消息，直到收到来自目标设备的确认(“ACK”)或错误(“NACK”)。

MOS enabled equipment and applications will retry when a timeout occurs. This applies to all messages on the same port.  

启用MOS的设备和应用程序将在超时发生时重试。这适用于同一端口上的所有消息。

Message acknowledgment on one port is independent of the flow of messages on the other port.

一个端口上的消息确认独立于另一个端口上的消息流。

If a message is not acknowledged, it and all subsequent waiting messages will be buffered.  
如果一个消息没有被确认，它和所有后续等待的消息将被缓冲。

Recommended Work Practice:  It is recommended that these messages be buffered in such a way that machine or application restart or reset will not destroy these buffered messages.

推荐的工作实践:建议对这些消息进行缓冲，使机器或应用程序重新启动或重置不会破坏这些缓冲的消息。

## 2.2 Profile 1 – Basic Object Workflow 概要1-基本的工作流
This profile allows a Media Object Server to push messages, which represent objects contained on the Media Object Server, to other machines. 

此配置文件允许媒体对象服务器将表示媒体对象服务器上包含的对象的消息推送到其他计算机。

### In addition to support for Profile 0, these additional messages are required for support of Profile 1: 除了对概要文件0的支持，这些额外的消息是支持概要文件1所必需的:

- mosAck
- mosObj
- mosReqObj
- mosReqAll
- mosListAll

### General Work Flow for Profile 1 概要1的一般工作流程

- Media Object Servers push ```<mosObj>``` messages describing media to the NCS. This description includes a pointer to the media object as well as descriptive metadata.

媒体对象服务器向NCS推送描述媒体的```<mosObj>```消息。此描述包括指向媒体对象的指针以及描述性元数据。

- The NCS exposes ```<mosObj>``` information to users through lists, searches or other mechanisms in such a way that pointers representing the media objects are able to be moved or copied into stories as Item References.  Item References are derived from ```<mosObj>``` information.

NCS通过列表、搜索或其他机制向用户公开```<mosObj>```信息，这种方式可以将表示媒体对象的指针作为Item References移动或复制到故事中。项目引用来源于```<mosObj>```信息。

- Optionally, an ActiveX control, provided by the Media Object Server Vendor, can be instantiated within the NCS UI.  This ActiveX control has the ability to form an Item Reference and pass it to the NCS for integration as an Item Reference into a Story. (See the MOS v2.8.4 ActiveX Specification)

可选地，媒体对象服务器供应商提供的ActiveX控件可以在NCS UI中实例化。此ActiveX控件能够形成项引用并将其传递给NCS，以便将项引用集成到故事中。(参见MOS v2.8.4 ActiveX规范)

- Optionally, activating a pointer within the NCS (for example: in a list, embedded in a Story, etc.) instantiates an ActiveX control, provided by the Media Object Server Vendor, within the NCS UI.  This ActiveX control provides, at a minimum, the ability to browse or display a proxy version of an object and also facilitates the integration of that object into an NCS Story as an Item Reference. (See the MOS v2.8.4 ActiveX Specification)

可选地，在NCS中激活一个指针(例如:在一个列表中，嵌入在一个故事中等)实例化一个ActiveX控件，由媒体对象服务器供应商提供，在NCS UI中。该ActiveX控件至少提供了浏览或显示对象的代理版本的能力，并且还方便将该对象作为项引用集成到NCS Story中。(参见MOS v2.8.4 ActiveX规范)

- The only MOS External Metadata (MEM) blocks that can be carried from the mosObj to the Item Reference are those with a ```<mosScope>``` of either “STORY” or “PLAYLIST”.

唯一可以从mosObj传输到Item Reference的MOS外部元数据(MEM)块是那些```<mosScope>```的“STORY”或“PLAYLIST”。

**Implementation Notes: 实现注意事项：**

```<mosObj>``` messages are sent from the Media Object Server to other applications to make them aware of objects stored on the Media Object Server.

```<mosObj>```消息从媒体对象服务器发送到其他应用程序，使它们知道存储在媒体对象服务器上的对象。

**Recommended Work Practice:**  Other machines can populate their own database structures from the data contained within the ```<mosObj>``` messages they receive.  It is possible then for these other applications to maintain a synchronized metadatabase describing objects contained within the Media Object Server.  

推荐工作实践:其他机器可以从它们接收到的```<mosObj>```消息中包含的数据填充它们自己的数据库结构。这样，这些其他应用程序就可以维护一个同步的元数据库，描述媒体对象服务器中包含的对象。

Other NCS applications have the opportunity to store and update a local metadatabase with this information.  These applications can then perform searches on the local metadatabase and retrieve pointers to objects stored on the Media Object Server with matching records.  These objects can then be referred to by unique ```<objID>``` without the immediate need to copy or move the essence of the object from the Media Object Server to the other applications.

其他NCS应用程序有机会使用这些信息存储和更新本地元数据库。然后，这些应用程序可以在本地元数据库上执行搜索，并检索存储在Media Object Server上的具有匹配记录的对象的指针。这些对象可以被unique ```<objID>```引用，而不需要立即将对象的本质从媒体对象服务器复制或移动到其他应用程序。

**Object Creation and Notification 创建对象和通知** 

When an object is created on a Media Object Server a ```<mosObj>``` message is pushed from the Media Object Server to a target application configured to receive this information.  The initial ```<mosObj>``` message will have a ```<status>``` value of “NEW”.

当在媒体对象服务器上创建对象时，```<mosObj>```消息将从媒体对象服务器推送到配置为接收此信息的目标应用程序。初始的```<mosObj>```消息将有一个```<status>```的值为" NEW "。

As metadata associated with an object stored on the Media Object Server changes, the Media Object Server needs to update the metadata already sent to other applications where it has been stored locally.  Subsequent ```<mosObj>``` messages with updated metadata are sent from the Media Object Server with a ```<status>``` value of “UPDATED”.

当与存储在媒体对象服务器上的对象关联的元数据发生变化时，媒体对象服务器需要更新已经发送到本地存储的其他应用程序的元数据。后续带有更新元数据的```<mosObj>```消息以```<status>```值" updated "从媒体对象服务器发送。

In regards to the ```<mosObj>``` “UPDATED” message; if metadata tags exist in the target MOS Object and are not present in the ```<mosObj>``` “UPDATED” message, the metadata tags in the target Item Reference should be left intact.
关于```<mosObj>``` " UPDATED "消息;如果目标MOS对象中存在元数据标签，并且在```<mosObj>``` " UPDATED "消息中不存在，则目标Item Reference中的元数据标签应该保持不变。

Also, if the intention is to remove a tag from the target MOS Object, it should be included in the ```<mosObj>``` “UPDATED” message with a null value.

此外，如果目的是从目标MOS对象中删除一个标签，它应该包含在```<mosObj>``` " UPDATED "消息中，并带有空值。

When the object is deleted from the Media Object Server or when the Media Object Server determines the object no longer has relevance to other devices, the Media Object Server sends a final ```<mosObj>``` message with a ```<status>``` of “DELETED”.

**Recommended Work Practice:** In many implementations both the target NCS and MOS sender need to have prior knowledge of each other stored in local configurations before messages can be meaningfully exchanged. 

**推荐的工作实践:** 在许多实现中，目标NCS和MOS发送方都需要在本地配置中存储彼此的先验知识，然后才能进行有意义的消息交换。

 It is possible, and sometimes desirable, to limit the number and type of objects which are pushed from the Media Object Server to other applications so that other applications are aware of only a subset of the entire population of objects stored on the Media Object Server.

限制从媒体对象服务器推送到其他应用程序的对象的数量和类型是可能的(有时也是可取的)，以便其他应用程序只知道存储在媒体对象服务器上的全部对象的子集。

Care should be taken to avoid unnecessary ```<mosObj>``` updates.

应该注意避免不必要的```<mosObj>```更新。  

For instance, if an object is being ingested or recorded by a media server the duration of that object could be expected to be constantly changing as the recording continues.  It is not reasonable to assume that other systems will want to receive updates every 1/10th of a second, every second, or even every few seconds when the recording is in progress.  Such frequent updates, in most systems, would not be useful and would only serve to consume network, disk I/O and CPU bandwidth. 

例如，如果一个对象正在被媒体服务器摄取或记录，那么随着记录的继续，该对象的持续时间可能会不断地改变。假设其他系统在录制过程中每十分之一秒、每一秒、甚至每几秒接收一次更新是不合理的。在大多数系统中，这种频繁的更新是没有用的，只会消耗网络、磁盘I/O和CPU带宽。 

```<mosObj>``` updates will be sent only at a frequency which is useful.  There may be exceptions to this general rule and thus the protocol does not specifically define a maximum or minimum update frequency.

```<mosObj>```更新将仅以有用的频率发送。这个一般规则可能有例外，因此协议没有明确定义最大或最小更新频率。

**Object IDs Must Be Unique 对象ID不能重复**

```<objID>```s are absolutely unique within the scope of the Media Object Server and are used to unambiguously reference media stored on a specific server.  The combination of ```<mosID>``` and ```<objID>``` will serve as a unique reference to an object on a specific server within an enterprise or multi-Media Object Server environment.  The ```<objID>``` associated with an object will never change.  Even if an object is moved from online, to nearline, to offline storage it will still use the same ```<objID>``` for unambiguous reference.

```<objID>```在媒体对象服务器范围内是绝对唯一的，用于明确引用存储在特定服务器上的媒体。```<mosID>```和```<objID>```的组合将作为企业或多媒体对象服务器环境中特定服务器上对象的唯一引用。与对象关联的```<objID>```永远不会改变。即使一个对象从在线移动到近线存储，到离线存储，它仍将使用相同的```<objID>```进行明确引用。

Applications should never, ever allow a user to enter or type an ```<objID>```.  Users should be presented with indirect methods, such as lists, drop downs, drag and drop operations, etc. to choose and manipulate objects and object pointers.

应用程序永远不应该允许用户输入或键入```<objID>```。应该向用户提供间接的方法，如列表、下拉列表、拖放操作等，以选择和操作对象和对象指针。

**Object Slugs are intended for display and use by Users 对象段是为用户显示和使用而设计的**

```<objSlug>```s are the non-unique, human readable analog to the unique, machine assigned ```<objID>```.  

```<objSlug>```是非唯一的，人类可读的模拟唯一的，机器分配的```<objID>```。

In short, ```<objSlug>```’s are for humans.  ```<objID>```’s are for machines.

简而言之，```<objSlug>```是给人类的。```<objID>```用于机器。

 ```<objSlug>```s can optionally be assigned or changed as necessary by users. ```<objID>```s can never be assigned or modified by users directly. 

```<objSlug>```s可以由用户根据需要随意分配或更改。```<objID>```永远不能被用户直接分配或修改。

**Recommended Work Practice:**  Display the ```<objSlug>``` to users and hide the ```<objID>```.

**推荐做法:** 向用户显示```<objSlug>```，隐藏```<objID>```。

The ```<objSlug>``` field will contain the primary one line reference or name for an object exposed to users.  This field is limited to 128 characters.

```<objSlug>```字段将包含向用户公开的对象的主要一行引用或名称。该字段限制为128个字符。

**Abstracts and Descriptions may contain more information**

**摘要和描述可能包含更多的信息**

The ```<mosAbstract>``` can contain a somewhat longer, but still brief, description of summary of the object which many applications may choose to alternately display.

```<mosAbstract>```可以包含一些较长的，但仍然简短的对象摘要的描述，许多应用程序可以选择交替显示。

The ```<description>``` will contain a verbose description of the object with information necessary to find the object via search functions.

```<description>```将包含对象的详细描述，其中包含通过搜索函数查找对象所需的信息。

**MEM blocks carry Metadata Payloads MEM块携带元数据载荷**

The ```<mosExternalMetadata>``` block (aka MOS MEM) is intended to be the mechanisms through which full and verbose descriptions of objects can be carried, which include the use of non-MOS schemas and tags for fielded data.  

```<mosExternalMetadata>```块(又名MOS MEM)旨在成为一种机制，通过该机制可以携带对象的完整和详细描述，其中包括对字段数据使用非MOS模式和标记。

The MEM is the mechanism by which MOS supports Metadata Schema Standards such as NewsML, SMEF, SMPTE, MPEG7 and user specific schemas.  MEM data blocks are not directly manipulated by the MOS Protocol and can be considered an information Payload which is carried between systems by the MOS Protocol.

MEM是MOS支持元数据模式标准(如NewsML、SMEF、SMPTE、MPEG7)和用户特定模式的机制。MEM数据块不直接由MOS协议操作，可以被认为是MOS协议在系统之间承载的信息有效载荷。

Because MEM blocks can potentially carry large volumes of information, and because this information may not be relevant to all aspects of MOS applications, it makes sense to specifically state the scope of processes to which this information may be relevant.  Thus, MEM blocks need only be carried as far into the process as is needed, and not unnecessarily consume network bandwidth, CPU or storage. 

因为MEM块可能携带大量信息，而且这些信息可能与MOS应用程序的所有方面都不相关，所以有必要具体说明与这些信息相关的进程范围。因此，MEM块只需要在需要的时候被带到进程中，而不会不必要地消耗网络带宽、CPU或存储。

The ```<mosScope>``` tag describes to what extent within an NCS type workflow the MEM block will be carried.  

```<mosScope>```标签描述了在NCS类型工作流中MEM块将被携带的程度。

A value of “OBJECT” implies that the MEM payload will be used for list and search purposes, but will not necessarily be carried into Stories or Play Lists/Content Lists. 

“OBJECT”的值意味着MEM有效负载将用于列表和搜索目的，但不一定会被带入故事或播放列表/内容列表。 

A value of “STORY” implies the MEM payload will be used like the “OBJECT” case, but will be further carried into MOS Item References embedded in Stories.  However, MEM Payloads with a ```<mosScope>``` of “STORY” are not carried into Play Lists/Content Lists.

“STORY”的值意味着MEM有效负载将像“OBJECT”案例一样使用，但将进一步带入嵌入在Stories中的MOS项目引用。但是，```<mosScope>```为“STORY”的MEM有效载荷不会被带入播放列表/内容列表。

A value of “PLAYLIST” implies the MEM payload will be used and included in all aspects of the production workflow, including embedding this information in the Item Reference in the Story and in Item References contained in the PlayList.

“PLAYLIST”的值意味着MEM有效载荷将被使用并包含在生产工作流的所有方面，包括将此信息嵌入故事中的项目引用和播放列表中包含的项目引用中。

**Exchanging Messages between MOS devices 在MOS设备之间交换消息**

To send a ```<mosObj>``` message from MOS to NCS:  

MOS向NCS发送```<mosObj>```消息

1)The MOS device will open a socket on the lower port to the NCS if it is not already openMOS

设备将在NCS的低端口上打开一个socket，如果它还没有打开

2)The MOS device will send the mosObj message 

MOS设备将发送mosObj消息

3)The MOS device will hold the socket open 

MOS设备保持socket打开

4)The MOS device will wait for a mosAck message to be returned on the same socket before either dropping the socket or transmitting the next message.

MOS设备将在丢弃socket或发送下一条消息之前等待在同一套接字上返回mosAck消息。

5)The MOS device can optionally send ```<heartbeat>``` messages at regular intervals to the remote machine and look for a response.

MOS设备可以有选择地定期向远程机器发送```<heartbeat>```消息并查找响应。

**Recommended Work Practice:** It is not necessary to disconnect the socket once the ACK has been received.  It may be more efficient and require less overhead to simply leave the socket open until the next message is transmitted, even if this is not immediate.  If the socket is dropped the application should re-establish the socket before the next message is transmitted.

**建议的工作方法:** 一旦收到ACK，就没有必要断开socket连接。简单地保持套接字打开直到传输下一条消息，即使这不是立即的消息，也可能更有效且需要更少的开销。如果套接字被丢弃，应用程序应该在下一个消息传输之前重新建立套接字。

**Important Application Note:**  When a socket is closed, either locally or remotely, care should be taken to ensure the socket is  completely disconnected.  This is a 4 step process involving communication between both machines.  It is normally taken care of at a level below application development.  However, if problems are experienced establishing a socket between machines after at least one socket connection has been established and then dropped, this may be a sign the first socket was not properly closed.  Check the status of all network connections on both machines. A socket status of  “FIN_WAIT_2” or “CLOSE_WAIT” on ports used for MOS communications indicates that there may be a problem.

**重要应用注意:** 在本地或远程关闭套接字时，应注意确保套接字完全断开。这是一个涉及两台机器之间通信的4步过程。它通常在应用程序开发以下的级别进行处理。但是，如果在至少建立了一个套接字连接之后，在机器之间建立套接字时遇到问题，那么这可能是第一个套接字没有正确关闭的迹象。检查两台机器上所有网络连接的状态。MOS通信端口上的套接字状态为“FIN_WAIT_2”或“CLOSE_WAIT”表示可能有问题。

**MOS message flow is strictly sequential MOS消息流是严格顺序的**

The Media Object Server will not send the next lower port message until the last message is acknowledged.  

直到最后一个消息被确认，媒体对象服务器才会发送下一个低端口消息。

Flow of message traffic on the upper port is unrelated to acknowledgements on the lower port and vice versa.

上层端口上的消息流量与下层端口上的确认无关，反之亦然。

If the value of ```<status>``` in the mosAck message is “NACK” then a more verbose error message is contained in ```<statusDescription>```.

如果在mosAck消息中```<status>```的值为“NACK”，则在```<statusDescription>```中包含一个更详细的错误消息。

**Data ownership and Synchronization数据所有权和同步**

Metadata sent from the Media Object Server, including descriptions, pointers and MEM blocks, cannot be changed by the NCS device.  No mechanisms exist to reflect such changes back into the Media Object Server.  Such an operation would be conceptually incompatible with the MOS Protocol.There is one exception: MOS metadata that was created by the NCS can be modified by the NCS. The ```<mosReqObjAction>``` message provides this capability.

从媒体对象服务器发送的元数据，包括描述、指针和MEM块，不能被NCS设备更改。不存在将此类更改反映回媒体对象服务器的机制。这样的操作在概念上与MOS协议不兼容。有一个例外:由NCS创建的MOS元数据可以被NCS修改。```<mosReqObjAction>```消息提供了此功能。

Users at an NCS workstation can change MOS related data via an ActiveX control should one be provided by the Media Object Server vendor.  The ActiveX can be instantiated within the NCS UI and provide the ability to edit, create, and delete MOS data.  This method is permitted since the vendor’s ActiveX control, not the NCS, modifies the object information.

如果媒体对象服务器供应商提供ActiveX控件，NCS工作站的用户可以通过ActiveX控件更改MOS相关数据。ActiveX可以在NCS UI中实例化，并提供编辑、创建和删除MOS数据的能力。这种方法是允许的，因为修改对象信息的是供应商的ActiveX控件，而不是NCS。

There may be times when an application may wish for the Media Object Server to send a full list of objects and descriptions.  This may happen on initial installation and integration of systems, or at any other time when an NCS device wishes to synchronize its ```<mosObj>``` metadatabase from the Media Object Server.  The ```<mosReqAll>``` and ```<mosListAll>``` messages are designed to facilitate this.  There are methods enabled by these messages.

有时应用程序可能希望媒体对象服务器发送对象和描述的完整列表。这可能发生在系统的初始安装和集成时，也可能发生在NCS设备希望从媒体对象服务器同步其```<mosObj>```元数据库的任何其他时间。```<mosReqAll>```和```<mosListAll>```消息就是为了促进这一点而设计的。这些消息启用了一些方法。

Method 1:

1.NCS sends a ```<mosReqAll>``` with a ```<pause>``` value of “0”

NCS发送一个```<mosReqAll>```和```<pause>```值" 0 "

2.MOS replies with a ```<mosAck>```, and then sends a series of ```<mosObj>``` messages encapsulated within a single ```<mosListAll>``` tag.

MOS以```<mosAck>```回复，然后发送一系列```<mosObj>```消息，这些消息封装在一个```<mosListAll>```标签中。

The first method enables the receiving NCS device to detect the start and end of the synchronization sequence.  It can also potentially consume large amounts of network, CPU and disk I/O bandwidth.

第一种方法使接收NCS设备检测同步序列的开始和结束。它还可能消耗大量的网络、CPU和磁盘I/O带宽。

Method 2:

1.NCS sends a ```<mosReqAll>``` with a ```<pause>``` value greater than zero.

NCS发送一个```<mosReqAll>```，其```<pause>```值大于零。

2.MOS replies with a ```<mosAck>```, and then sends a series of individual ```<mosObj>``` messages.

MOS应答一个```<mosAck>```，然后发送一系列单独的```<mosObj>```消息。

The value of ```<pause>``` indicates the number of seconds the MOS will  pause in between ```<mosObj>``` messages intended for synchronization.

```<pause>```值表示MOS在```<mosObj>```消息之间暂停的秒数。

Other ```<mosObj>``` messages can be transmitted by the MOS between and concurrent with ```<mosObj>``` messages created as a result of the ```<mosReqAll> ```request.  For instance, new objects, updates and deletions caused by workflow interaction.

其他```<mosObj>```消息可以通过MOS在```<mosReqAll>```请求创建的```<mosObj>```消息之间传输并与之并发。例如，由工作流交互引起的新对象、更新和删除。

The second method is advantageous as it has less impact on MOS and NCS resource bandwidth, but there is no differentiation of ```<mosObj>``` messages intended for synchronization as opposed to those generated as a result of normal work flow.

第二种方法是有利的，因为它对MOS和NCS资源带宽的影响较小，但是用于同步的```<mosObj>```消息与作为正常工作流结果生成的消息没有区别。

The ```<mosReqObj>``` message is rarely used in actual operation but must be supported so that it can be used as a diagnostic tool..

```<mosReqObj>```消息在实际操作中很少使用，但必须支持，以便用作诊断工具。 

## 2.3 Profile 2 – Basic Running Order/Content List Workflow 概要2-基本的运行顺序/内容列表工作流

Profile two gives a NCS the ability to build dynamic Running Order/Content List sequences of Item References within a Media Object Server.

配置文件二使NCS能够在媒体对象服务器中构建项目引用的动态运行顺序/内容列表序列。

In addition to support for Profiles 0 and 1, these additional messages are required for support of Profile 2:

除了对Profile 0和1的支持外，这些额外的消息还需要对Profile 2的支持:

**“roConstruction” family of messages “roConstruction” 消息簇**

- roAck
- roCreate
- roReplace
- roDelete
- roReq
- roList
- roMetadataReplace
- roDelete
- roElementStat
- roElementAction
- roReadyToAir

**Included only for backwards compatibility:仅包含向后兼容：**

- roStoryAppend
- roStoryInsert
- roStoryReplace
- roStoryMove
- roStoryMoveMultiple
- roStorySwap
- roStoryDelete
- roItemInsert
- roItemReplace
- roItemMoveMultiple
- roItemDelete
- roStat
- roItemStat

### General Work Flow for Profile 2 概要2的一般工作流程

- NCS Stories containing Item References can be placed into Running Orders (RO’s are also referred to as Content Lists).  

包含项目引用的NCS故事可以放置到运行订单中(RO也称为内容列表)。

- The NCS examines all Stories in a RO/Content List, extracts the Item References and uses these to build Playlists or Content Sequences within the parent Media Server machine.

NCS检查RO/内容列表中的所有故事，提取项目引用，并使用它们在父媒体服务器机器中构建播放列表或内容序列。

- Playlists built in the Media Object Server by the NCS are filtered so they contain only Items which are stored on the target device.  

由NCS在媒体对象服务器中构建的播放列表被过滤，因此它们只包含存储在目标设备上的项目。

For instance, if a Running Order/Content List contains one story with embedded Item References from three different Media Object Servers, this single story would result in the creation of three Playlist/ContentLists – one in each of the Media Object Servers represented in the Story’s Item References.  Each Playlist/Content List would contain only one Item – the Item which references an Object stored on the local machine.  

例如，如果一个运行顺序/内容列表包含一个故事，其中嵌入了来自三个不同媒体对象服务器的项目引用，那么这一个故事将导致创建三个播放列表/内容列表——在故事的项目引用中表示的每个媒体对象服务器中都有一个。每个播放列表/内容列表将只包含一个项目-项目引用存储在本地机器上的对象。

In practice, this means that a Story which contains Item References for a Video Object, a CG Object and a Still Store Object will create three different playlists – one in the Video Server, one in the CG Server and one in the Still Store Server.  Each playlist would contain a single Item.

在实践中，这意味着包含视频对象、CG对象和静态存储对象的项目引用的故事将创建三个不同的播放列表——一个在视频服务器中，一个在CG服务器中，一个在静态存储服务器中。每个播放列表将包含一个单独的Item。

Exceptions to this rule are machines which conform to Profiles 4 and 5. 

该规则的例外是符合概要4和概要5的机器。

- Only MOS External Metadata (MEM) blocks included in Item References with a ```<mosScope>``` of “PLAYLIST” are included in construction messages.  MEM blocks with a ```<mosScope>``` of “STORY” are stripped and not sent.

只有包含在“PLAYLIST”的```<mosScope>```的项目引用中的MOS外部元数据(MEM)块被包含在构造消息中。具有```<mosScope>```的“STORY”的MEM块被剥离并且不发送。

- The NCS provides the Parent Media Object Server a list pointing to Objects that are in the same order as they are used in the Play List/Content List.  

NCS为父媒体对象服务器提供一个指向对象的列表，这些对象的顺序与它们在播放列表/内容列表中使用的顺序相同。

- The Media Object Server must always keep track of the list sequence sent from the NCS without making changes to it.  However, the MOS Device may choose to execute this list out of sequence without changing the list itself. 

媒体对象服务器必须始终跟踪从NCS发送的列表序列，而不需要对其进行更改。然而，MOS设备可以选择不按顺序执行这个列表而不改变列表本身。

- As the content list is changed in the NCS, messages are dynamically sent from the NCS to the Media Object Server to insert, replace, delete, or otherwise resequence the contextual list of objects. This is a dynamic process and is not static.  

当内容列表在NCS中发生更改时，消息将从NCS动态地发送到媒体对象服务器，以插入、替换、删除或以其他方式重新排序对象的上下文列表。这是一个动态的过程，而不是静态的。

- As objects identified by Item References are rendered or played to air, the status of these objects is sent from the MOS to the NCS via the ```<roElementStat>``` message. 

当Item References标识的对象被渲染或播放时，这些对象的状态将通过```<roElementStat>```消息从MOS发送到NCS。

- Finally, when the production of content within the NCS is complete, the NCS issues a final command to delete the RO/Content List.

最后，当NCS内的内容生产完成时，NCS发出删除RO/内容列表的最终命令。

**Important Implementation Notes: 重要实施注意事项：**

1. Connectivity between NCS and MOS device is expected to operate continuously and without routine interruption.

NCS和MOS设备之间的连接有望持续运行，没有常规中断。

2. Brief unplanned discontinuities in operation of either NCS or MOS, or connectivity between them, will be viewed as an error condition.

NCS或MOS运行中短暂的计划外中断，或它们之间的连接，将被视为错误条件。

3. Discontinuities which result in un-ACK’d messages will be handled by buffering messages in the transmitter until they are ACK’d by the receiver.

导致未ACK消息的不连续将通过在发送端缓冲消息来处理，直到它们被接收端ACK为止。

4. Devices will not attempt to transmit further messages until the current message is acknowledged.

在当前消息被确认之前，设备将不会试图传输进一步的消息。

5. Message transmissions which do not receive a response will be retried at intervals until a response is received.  

未收到响应的消息传输将每隔一段时间重试一次，直到收到响应为止。

6. An ACK message signifies that: ACK消息表示：
- The message was received and parsed correctly 

正确的接收并解析了消息

- The data contained in the message was saved or does not need be saved by the receiver

接收方已保存或不需要保存消息中包含的数据

- Metadata objects (rundowns, stories, items, and objects as metadata) within sent messages are assumed and actually do exist in the receiver.

在发送的消息中假设元数据对象(运行、故事、项目和作为元数据的对象)，并且实际上存在于接收者中。

However any existence checks or status checks regarding material / essences are typically not performed at this time, but when further operation requires it.

然而，任何关于物质/本质的存在性检查或状态检查通常不会在此时执行，而是在进一步操作需要时执行。

**Very Important Note: 重要提示：**

**Changes to the list sequence are made relative to existing elements in the list.  This allows a system to transmit only the changes to a list without sending the entire list, top to bottom.  Thus, it is absolutely critical that all messages be applied in the order they are received.  If a message in a sequence is not applied or “missed” then it is guaranteed that all subsequent messages will cause the sequence in the MOS to be even further out of sequence.  **

** 对列表序列的更改是相对于列表中的现有元素进行的。这允许系统只将更改传输到列表，而不发送从上到下的整个列表。因此，按照接收的顺序应用所有消息是绝对关键的。如果序列中的消息没有应用或“错过”，那么可以保证所有后续消息将导致MOS中的序列进一步偏离序列。**

**Recommended Work Practice: **It is recommended that after an object is inserted into a playlist by the NCS, either as a result of RO creation or RO modification, that the MOS system, in addition to providing the ACK, send a following ```<roElementStat>``` message to the NCS. 

推荐工作实践:建议当一个对象被NCS插入到播放列表中时，无论是RO创建的结果还是RO修改的结果，MOS系统除了提供ACK之外，还向NCS发送一个```<roElementStat>```消息。

Exchanging Messages between MOS devices 在MOS设备之间交换消息

To send one of the “roConstruction” messages from an NCS to a MOS:  

从NCS向MOS发送一条“roConstruction”消息:

1. The NCS device will open a socket on the upper port to the MOS if it is not already open NCS

设备将打开MOS上端口的一个插座，如果它还没有打开的话

2. The NCS will send the roConstruction message 

NCS将发送roConstruction消息

3. The NCS will hold the socket open 

NCS将保持socket的打开

4. The NCS will wait for a roAck message to be returned on the same socket before either dropping the socket or transmitting the next message.

NCS将等待同一套接字上返回roAck消息，然后再丢弃套接字或发送下一条消息。

5. The NCS can optionally send ```<heartbeat>``` messages at regular intervals to the remote machine and look for a response.

NCS可以有选择地定期向远程计算机发送```<heartbeat>```消息并查找响应。

Recommended Work Practice: It is not necessary to disconnect the socket once the ACK has been received.  It is more efficient and requires less overhead to simply leave the socket open until the next message is transmitted, even if this is not immediate.  If the socket is dropped the application should re-establish the socket before the next message is transmitted.  It is a good idea to establish and maintain the socket connection continuously as this gives the other application the opportunity to monitor continuity.

建议的工作方法:一旦收到ACK，就没有必要断开socket连接。简单地保持套接字打开直到传输下一条消息，即使这不是立即的消息，也更有效，所需的开销更少。如果套接字被丢弃，应用程序应该在下一个消息传输之前重新建立套接字。连续地建立和维护套接字连接是个好主意，因为这给了其他应用程序监视连续性的机会。

Important Application Note:  When a socket is closed, either locally or remotely, care should be taken to ensure the socket is completely disconnected.  This is a 4 step process involving communication between both machines.  It is  normally taken care of at a level below application development.  However, if problems are experienced establishing a socket between machines after at least one socket connection has been established and then dropped, this may be a sign the first socket was not properly closed.  Check the status of all network connections on both machines. Indications of  “FIN_WAIT_2” or “CLOSE_WAIT” on ports used for MOS communications are a sign of a problem.

重要应用注意:在本地或远程关闭套接字时，应注意确保套接字完全断开。这是一个涉及两台机器之间通信的4步过程。它通常在应用程序开发以下的级别进行处理。但是，如果在至少建立了一个套接字连接之后，在机器之间建立套接字时遇到问题，那么这可能是第一个套接字没有正确关闭的迹象。检查两台机器上所有网络连接的状态。在用于MOS通信的端口上显示“FIN_WAIT_2”或“CLOSE_WAIT”表示有问题。

**MOS message flow is strictly sequential MOS消息流是严格顺序的**

The Media Object Server will not send the next upper port message until the last message is acknowledged.  
直到最后一个消息被确认，媒体对象服务器才会发送下一个上端口消息。

Flow of message traffic on the lower port is unrelated to acknowledgements on the upper port and vice versa.
下端口上的消息流量与上端口上的确认无关，反之亦然。

If the value of ```<status>``` in the roAck message is “NACK” then a more verbose error message is contained in ```<statusDescription>```.
如果roAck消息中的```<status>```值为“NACK”，则```<statusDescription>```中包含更详细的错误消息。

**Recommended Work Practice:** Some devices wait only a finite time for a response.  If this response is not received they will transmit an  unacknowledged message again.  It is recommended that all devices provide acknowledgement of messages within a maximum of 60 seconds of receipt.  The faster ACK messages are received the more efficiently integrated systems will function.  Please keep in mind unnecessary cumulative delayed responses will have an adverse effect in high message environments.

推荐的工作实践:有些设备只等待有限的响应时间。如果没有收到此响应，他们将再次发送未确认的消息。建议所有设备在收到消息后最多60秒内提供消息确认。ACK消息接收得越快，集成系统的工作效率就越高。请记住，不必要的累积延迟响应将在高消息环境中产生不利影响。

If a MOS device receives a message from the NCS which references an ```<roID>``` or ```<storyID>``` which is not known to the MOS within the context of the application of the message, then the MOS device will assume there has been a prior error in communication with the NCS.  The MOS will then request a full list of the Running Order/Content List from the NCS via the ```<roReq>``` message to the NCS and the ```<roList>``` response to the MOS.

如果MOS设备从NCS接收到一条消息，该消息引用了一个```<roID>```或```<storyID>```，而在该消息的应用上下文中，MOS设备不知道该```<roID>```或```<storyID>```，那么MOS设备将假定在与NCS的通信中存在先前的错误。MOS将通过向NCS发送```<roReq>```消息和向MOS发送```<roList>```响应向NCS请求运行订单/内容列表的完整列表。

For instance, if a MOS device receives an ```<roElementAction>``` message which references an unknown ```<roID>```, ```<storyID>``` or ```<itemID>```, the MOS device will send an ```<roReq>``` message to the NCS which includes the ```<roID>```.  The NCS will then respond with an ```<roList>``` message which includes the entire current context of the RO/Content List.

例如，如果一个MOS设备接收到一个```<roElementAction>```消息引用一个未知的```<roID>```， ```<storyID>```或```<itemID>```， MOS设备将发送一个```<roReq>```消息到NCS，其中包括```<roID>```。NCS随后将响应一条```<roList>```消息，其中包括RO/Content List的整个当前上下文。

Recommended Work Practice: “ro” messages allow the NCS to dynamically transmit a sequence of objects to a MOS device.  The MOS device then determines what to do with this list.  In the case of video and audio equipment, this list from the NCS often represents the sequence to be played on air.  Just because content is presented in an ordered list does not imply an absolute need to actually execute the list in order.  Specific applications may allow users to “hop around” and execute the list out of order without actually changing the order of the list.

建议工作实践:“ro”消息允许NCS动态地向MOS设备传输对象序列。MOS设备然后决定如何处理这个列表。在视频和音频设备的情况下，来自NCS的列表通常表示要在空中播放的序列。仅仅因为内容是在有序列表中显示的，并不意味着绝对需要实际按顺序执行列表。特定的应用程序可能允许用户“跳来跳去”，并在不实际改变列表顺序的情况下无序地执行列表。

Important Note:  If for any reason the sequence of the Running Order/Content List on the MOS device is intentionally changed such that it no longer represents the sequence as transmitted from the NCS, the MOS device will immediately send a series of ```<roElementStat>``` messages to the NCS with a ```<status>``` of “DISCONNECTED” and ACK all subsequent “ro” messages with a ```<status>``` of “DISCONNECTED”. 

重要提示:如果由于任何原因，MOS设备上的运行顺序/内容列表的顺序被故意改变，使得它不再代表从NCS传输的顺序，MOS设备将立即向NCS发送一系列```<roElementStat>```消息，其中```<status>```为" DISCONNECTED "，并ACK所有后续的" ro "消息，其中```<status>```为" DISCONNECTED "。

The MOS device can recover synchronization with the NCS by sending an ```<roReq>``` message to the NCS and receiving a full ```<roList>``` message in return.  Information in the ```<roList>``` message will be used to replace the list previously modified through user input in the MOS device.

MOS设备可以通过向NCS发送```<roReq>```消息并接收完整的```<roList>```消息来恢复与NCS的同步。```<roList>```消息中的信息将用于替换先前通过用户输入在MOS设备中修改的列表。

The MOS device can optionally send an ```<roElementStat>``` message to the NCS indicating the RO/Content List is under manual or NCS control.

MOS设备可以选择向NCS发送```<roElementStat>```消息，表示RO/Content List处于手动或NCS控制之下。

The ```<roElementAction>``` message in MOS v2.8 functionally replaces the following messages used in older versions of the protocol:  
MOS v2.8中的```<roElementAction>```消息功能上替代了在协议的旧版本中使用的以下消息:

- roStoryAppend
- roStoryInsert
- roStoryReplace
- roStoryMove
- roStoryMoveMultiple
- roStorySwap
- roStoryDelete
- roItemInsert
- roItemReplace
- roItemMoveMultiple
- roItemDelete

**Important Note:**

In future versions of the MOS Protocol support for these messages will be dropped.  At present, applications and devices claiming support for MOS v2.8.4 Profile 2 must support all of these messages for backwards compatibility plus the functionally equivalent ```<roElementAction>``` which will be forward compatible.

在未来的MOS协议版本中，将不再支持这些消息。目前，声称支持MOS v2.8.4 Profile 2的应用程序和设备必须支持所有这些向后兼容的消息，加上功能等效的```<roElementAction>```，这将是向前兼容的。

The ```<roReadyToAir>``` message, sent from the NCS to the MOS device, is used to indicate that a specified RO/Content List is editorially approved or not approved for output.  This message has no direct impact on MOS message flow or sequencing.  It is up to individual vendors and customers to determine what work practices and functionality may be linked to this message.

```<roReadyToAir>```消息，从NCS发送到MOS设备，用于指示指定的RO/Content List是否被编辑批准输出。此消息对MOS消息流或排序没有直接影响。由各个供应商和客户决定哪些工作实践和功能可能与此消息相关联。

## 2.4 Profile 3 – Advanced Object Based Workflow 概要3-基于对象的高级工作流

This Profile allows an NCS to request a Media Object Server to create a new object with specific properties, attributes and metadata description.  It also allows a Media Object Server to replace an Item Reference embedded within a specific Story/Running Order, and request that a MOS device return a list of mosObj descriptions which meet certain search criteria.

该配置文件允许NCS请求媒体对象服务器创建一个具有特定属性、属性和元数据描述的新对象。它还允许媒体对象服务器替换嵌入在特定故事/运行顺序中的项目引用，并请求MOS设备返回符合特定搜索条件的mosObj描述列表。

**In addition to support for Profiles 0, 1 and 2, these additional MOS Protocol Messages must be supported for Profile 3:**

除了对配置文件0,1和2的支持外，配置文件3必须支持这些附加的MOS协议消息:
```
   mosObjCreate
   mosItemReplace
   mosReqObjList family of messages
      mosReqSearchableSchema
      mosListSearchableSchema
      mosReqObjList
      mosObjList
   mosReqObjAction
```

### General Work Flow for Profile 3 概要3的一般工作流程
 
**The ```<mosObjCreate>``` and ```<mosReqObjAction>``` messages**

- An NCS or NCS user wishes to create a new object on a Media Object Server.

NCS或NCS用户希望在媒体对象服务器上创建一个新对象。

- The NCS sends a request to the Media Object Server, via the ```<mosObjCreate>``` message, to create a new Object or Place Holder to the Media Object Server. 

NCS通过```<mosObjCreate>```消息向媒体对象服务器发送请求，为媒体对象服务器创建一个新的对象或占位符。

- Within the ```<mosObjCreate>``` message the NCS sends a description and metadata for the new object. 

在```<mosObjCreate>```消息中，NCS发送新对象的描述和元数据。

- The Media Object Server responds with a ```<mosAck>``` message, which includes:

媒体对象服务器响应一个```<mosAck>```消息，其中包括:

- If the object was created, a ```<status>``` value of  “ACK” and a ```<statusDescription>``` which contains the new ```<objID>``` value.

如果对象已创建，则```<status>```值为“ACK”，```<statusDescription>```包含新的```<objID>```值。

- If the object was not created, a ```<status>``` value of “NACK” and a ```<statusDescription>``` which contains a textual error message.

如果没有创建该对象，则```<status>```值为" NACK "， ```<statusDescription>```包含文本错误消息。

- If the Object was created as a result of the request, the Media Object Server also sends a new ```<mosObj>``` message on the lower port.  This message will contain the full object description, pointer and metadata.

如果该对象是由于请求而创建的，媒体对象服务器还会在较低的端口上发送一个新的```<mosObj>```消息。该消息将包含完整的对象描述、指针和元数据。

- The NCS may also modify or delete the Object or Placeholder that it created, using the mosReqObjAction message.

NCS也可以使用mosReqObjAction消息修改或删除它创建的对象或占位符。

- Recommended Work Practice: Media Objects created with this message may be either real or virtual.  When an ```<objID>``` is returned it will eventually reference an actual Media Object.

推荐工作实践:使用此消息创建的媒体对象可以是真实的，也可以是虚拟的。当```<objID>```返回时，它将最终引用一个实际的媒体对象。

The ```<mosItemReplace>``` message

- A Media Object Server wishes to replace all or part of an Item Reference embedded in a Story.

媒体对象服务器希望替换故事中嵌入的全部或部分项目引用。

- Story data is “owned” by the NCS and cannot be changed by the Media Object Server.

故事数据由NCS“拥有”，不能由媒体对象服务器更改。

- Item Data that is copied from Object Data is “owned” by the Media Object Server and can be changed, even though it is embedded in a Story.

从对象数据复制的项目数据由媒体对象服务器“拥有”，并且可以更改，即使它嵌入在故事中。

- Although the Item Reference can be changed by the Media Object Server, its position within the Story cannot.

虽然媒体对象服务器可以更改项目引用，但不能更改其在故事中的位置。

- The Media Object Server sends a ```<mosItemReplace>``` message, referencing the ```<roID>```, ```<storyID>``` and ```<itemID>``` which points to the Item Reference to be changed.

媒体对象服务器发送一个```<mosItemReplace>```消息，引用```<roID>```， ```<storyID>```和```<itemID>```，它们指向要更改的项目引用。

- The NCS will replace or merge the data in the ```<item>``` structure. (See the protocol definition for ```<mosItemReplace>``` for specifics).

NCS将替换或合并```<item>```结构中的数据。(详见```<mosItemReplace>```的协议定义)。

- The NCS will respond with an ```<roAck>``` message, and if successful:

NCS将响应一个```<roAck>```消息，如果成功:

- ```<roAck>``` will have a ```<status>``` value of “ACK”.

```<roAck>```将有一个```<status>```值为"ACK"。

- The NCS will send a further and independent ```<roStoryReplace>```, ```<roItemReplace>```, or ```<roElementAction>``` message, which the Media Object Server must accept and ACK.

NCS将进一步发送一个独立的```<roStoryReplace>```， ```<roItemReplace>```，或```<roElementAction>```消息，媒体对象服务器必须接受并确认。

- If Profile 4 is supported, the NCS will also send an independent ```<roStorySend>``` message which must also be accepted and ACK’d.

如果Profile 4被支持，NCS也将发送一个独立的```<roStorySend>```消息，该消息也必须被接受并被ACK。

The ```<mosReqObjList>``` family of messages

- An NCS Server or NCS Client, communicating with the MOS on the new port 10542, may receive a list of mosObj messages which meet certain search criteria.

NCS服务器或NCS客户端在新的端口10542上与MOS通信，可能会收到符合某些搜索条件的mosObj消息列表。

- For a general search, the NCS or NCS Client sends a mosReqObjList message with a simple search string as the value of the ```<generalSearch>``` tag.

对于一般搜索，NCS或NCS客户端发送一个mosReqObjList消息，其中包含一个简单的搜索字符串作为```<generalSearch>```标记的值。

- Logical operators are allowed in this string. 

在此字符中允许使用逻辑运算符

- The MOS devices will search its database for this general search term.  The internal data fields to which the MOS applies this search term is determined by the MOS.

MOS设备将在其数据库中搜索这个通用搜索词。MOS对其应用此搜索词的内部数据字段由MOS决定。

- For a field specific search, the NCS or NCS client must first ask the MOS device for a list of field definitions, in the form of a schema.

对于特定于字段的搜索，NCS或NCS客户端必须首先以模式的形式向MOS设备请求字段定义列表。

- The NCS or NCS client sends a mosReqSearchableSchema message to the MOS. 

NCS或NCS客户端向MOS发送一个mosReqSearchableSchema消息。

- The MOS returns a list of schema pointers, in the form of URI’s, to the NCS or NCS client in the mosListSearchableSchema message.

MOS在mosListSearchableSchema消息中向NCS或NCS客户端返回一个URI形式的模式指针列表。

- If the mosListSearchableSchema message contains no URI’s, then the NCS should recognize that the MOS device does not support field specific searching.

如果mosListSearchableSchema消息不包含URI，那么NCS应该识别MOS设备不支持字段特定的搜索。

- The NCS or NCS client then retrieves the schema and specifies field(s) to search with the value of the ```<searchField>``` tag(s) in the mosReqObjList message.

NCS或NCS客户端然后检索模式，并使用mosReqObjList消息中的```<searchField>```标记的值指定要搜索的字段。

- Multiple ```<searchField>``` tags can be included in within a single ```<searchGroup>``` structure. All ```<searchField>``` tags will be logically “AND”ed.

多个```<searchField>```标签可以包含在一个```<searchGroup>```结构中。所有```<searchField>```标签将在逻辑上被“AND”。

- Multiple ```<searchGroup>``` structures can be included.  These will be logically “OR”ed.

可以包含多个```<searchGroup>```结构。这些将在逻辑上被“或”。

- The MOS device then returns a sequence of mosObj messages which meet the search criteria.

MOS设备返回符合搜索条件的mosObj消息序列。

- These messages are encapsulated in the mosObjList message.

这些消息封装在mosObjList消息中。

- The information in the mosObj messages, including objIDs can be used as normal by the NCS or NCS Client.

mosObj消息中的信息，包括objid可以被NCS或NCS客户端正常使用。

It is recommended that this family of messages be used to re-synchronize the NCS and MOS devices instead of the older mosReqAll message.

建议使用这组消息来重新同步NCS和MOS设备，而不是旧的mosReqAll消息。

## 2.5 Profile 4 – Advanced  RO/Content List Workflow 概要4 -高级RO/内容列表工作流程

This profile enables a device to request a full list of all Running Orders/Content Collections under MOS control in an NCS.  It also allows any device to receive the full context of data associated with a Running Order/Content List and send contextual “cues” to the parent Media Object Server.

该配置文件允许设备请求NCS中MOS控制下的所有运行订单/内容集合的完整列表。它还允许任何设备接收与运行顺序/内容列表相关的数据的完整上下文，并向父媒体对象服务器发送上下文“线索”。

In addition to support for Profiles 0, 1 and 2, these additional MOS Protocol Messages must be supported for Profile 4:
除了对配置文件0、1和2的支持外，配置文件4必须支持这些附加的MOS协议消息:

- roReqAll
- roListAll
- roStorySend

**General Work Flow for Profile 4 配置文件4的一般工作流程**

```<roReqAll>``` and ```<roListAll>``` are functionally similar to ```<roReq>``` and ```<roList>```.  ```<roReqAll>```和```<roListAll>```功能类似于```<roReq>```和```<roList>```。

```<roReqAll>``` is a request from the MOS device to the NCS for a list of all MOS Active Running Orders.  ```<roListAll>``` is the response from the NCS.  This list contains the ```<roID>```, ```<roSlug>``` and other metadata.  For a full listing of the contents of the RO the MOS device must issue a subsequent ```<roReq>``` using a ```<roID>``` from the ```<roListAll>``` message.

```<roReqAll>```是MOS设备向NCS请求所有MOS活动运行命令的列表。```<roListAll>```是来自NCS的响应。这个列表包含```<roID>```， ```<roSlug>```和其他元数据。对于RO内容的完整列表，MOS设备必须使用```<roListAll>```消息中的```<roID>```发出后续的```<roReq>```。

```<roStorySend>``` is a method by which the NCS can send the complete body of a story to another device.```<roStorySend>```是一种方法，通过该方法NCS可以将故事的完整主体发送到另一个设备。

This is useful for prompters and publishing devices which must be aware not only of the sequence of stories but also the full body of text and metadata for each story, which is not otherwise sent.

这对于提词器和发布设备非常有用，因为它们不仅必须知道故事的顺序，而且必须知道每个故事的全部文本和元数据，这些文本和元数据不会以其他方式发送。

Recommended Work Practice: To send a complete list of stories associated with a Running Order along with the bodies of all Stories, the NCS must first construct a playlist in the Media Object Server using the “roConstruction” messages, taking care to send *all* ```<story>``` structures, not just Stories which contain ```<item>``` structures belonging to a specific device. (Normal practice is to use “roConstruction” messages to send only ```<story>``` structures that contain ```<items>``` belonging to the parent Media Object Server.)  This is followed by an ```<roStorySend>``` message for each of the Stories in the NCS Running Order/Content Collection.  In this way changes to the order of the Stories can be communicated without retransmitting Story objects.  Likewise, a Story can be updated without making a change to the Story Sequence.  

推荐工作实践:为了发送与运行顺序相关的完整故事列表以及所有故事的主体，NCS必须首先在媒体对象服务器中使用“roConstruction”消息构造一个播放列表，注意发送*all* ```<story>```结构，而不仅仅是包含属于特定设备的```<item>```结构的故事。(通常的做法是使用“roConstruction”消息只发送包含属于父媒体对象服务器的```<items>```的```<story>```结构。)接下来是一个```<roStorySend>```消息，用于NCS运行顺序/内容集合中的每个故事。通过这种方式，可以在不重传Story对象的情况下对Story的顺序进行更改。同样地，故事可以在不改变故事序列的情况下进行更新。

When changing the sequence of an Running Order/Content List which is linked to a MOS device via “roConstruction” and ```<roStorySend>``` messages, it is important to use the ```<roElementAction<>``` message to effect moves in the story sequence, rather than using options for delete and insert.  Once a story is deleted from the list the receiving device may assume the body of the story is no longer needed and delete it, thus requiring an unnecessary and repetitive ```<roStorySend>``` message after the ```<roElementAction>``` “insert” command.

当改变一个通过“roConstruction”和```<roStorySend>```消息链接到MOS设备的运行顺序/内容列表的顺序时，使用```<roElementAction<>```消息来影响故事序列中的移动，而不是使用删除和插入选项是很重要的。一旦故事从列表中删除，接收设备可能会认为故事正文不再需要并删除它，因此在```<roElementAction>``` " insert "命令后需要一个不必要且重复的```<roStorySend>```消息。

As the status of the Story changes in the MOS device the MOS device should send roElementStat messages for that story to the NCS.

当故事在MOS设备中的状态发生变化时，MOS设备应该为该故事向NCS发送roElementStat消息。 

## 2.6 Profile 5 – Item Control 概要5-项目控制

This profile enables applications to send “cue” and control commands to Media Object Servers

该配置文件允许应用程序向媒体对象服务器发送“提示”和控制命令

In addition to support for Profiles 0, 1 and 2, these additional MOS Protocol Messages must be supported for Profile 5:

除了对配置文件0、1和2的支持外，配置文件5必须支持这些附加的MOS协议消息:

- roItemCue
- roCtrl
 
```<roItemCue>``` is a method used to signal or “cue” a parent MOS device at a specific time.

This message is for notification only, but can be used by the parent Media Object Server to allow other applications to trigger rendering, publishing or output of a specific Item Reference to an Object at a specific time, which can be in the future.  This is not a specific command to play or take action on an object.

此消息仅用于通知，但可由父媒体对象服务器使用，以允许其他应用程序在特定时间触发对对象的特定项引用的呈现、发布或输出，这可能是在未来。这不是播放或对对象采取行动的特定命令。

```<roCtrl>``` is a method used to signal or “cue” a parent MOS device at a specific time.

This message allows other devices to send specific and unambiguous “PLAY”,” “EXECUTE”,” “PAUSE”,” “STOP”,” AND “SIGNAL” commands to a Media Object Server.  Though these messages were originally intended for control of audio and video servers, their application should not be thought of as limited to these types of output devices.

 此消息允许其他设备向媒体对象服务器发送特定且明确的“播放”、“执行”、“暂停”、“停止”和“信号”命令。虽然这些消息最初用于控制音频和视频服务器，但它们的应用不应该被认为仅限于这些类型的输出设备。

Application Note:  The use and timing of these messages is subject to network propagation and application processing latency.  Synchronicity and frame accuracy can be achieved in the application of the ```<roItemCue>``` message if an event to which it is linked can be anticipated by an amount of time equal to or greater than total link latency.  The ```<roEventTime>``` can then be set to an appropriate future value which in effect leads system latency.

应用程序注意:这些消息的使用和时间取决于网络传播和应用程序处理延迟。如果```<roItemCue>```消息所链接的事件可以在等于或大于总链接延迟的时间内被预期，则可以在```<roItemCue>```消息的应用程序中实现同步性和帧精度。```<roEventTime>```可以被设置为一个合适的未来值，这实际上会导致系统延迟。

## 2.7 Profile 6 – MOS Redirection 概要6-MOS重定向

This Profile provides a mechanism for ```<item>``` structures containing media objects from one server to be meaningfully included in messages sent to a server other than the one on which they are immediately stored.  This information enables servers to automate the transfer of these objects between machines, using methods independent of the MOS Protocol.

该配置文件提供了一种机制，使包含来自一个服务器的媒体对象的```<item>```结构能够有意义地包含在发送到另一个服务器的消息中，而不是立即存储它们的服务器。这些信息使服务器能够使用独立于MOS协议的方法在机器之间自动传输这些对象。

Profile 6 requires full support for Profiles 0, 1 and 2 and can be applied to Profiles 3, 4 and 5

概要6需要对概要0、1和2的完全支持，并且可以应用于概要3、4和5

Fully Qualified MOS ID 全合格MOS ID
 
Profile 6 does not include any additional MOS messages.  However, it does require that all MOS device compatible with Profile 6 use a specific naming convention for ```<mosID>```’s and ```<ncsID>```’s of this form:

概要文件6不包括任何额外的MOS消息。但是，它确实要求所有与Profile 6兼容的MOS设备对以下形式的```<mosID>```和```<ncsID>```使用特定的命名约定:

```<family>```.```<machine>```.```<location>```.```<enterprise>```.mos

Where ```<location>``` and ```<enterprise>``` are optional.
 
This is called a “Fully Qualified MOS ID”

For example, these are valid Fully Qualified MOS ID’s:

aveed.server2.camden.cbs.mos

tornado.mach2.wjla.allbritton.mos

Quantuml.VidServ2.mos

Sonny.point77.city.company.mos

Using this naming convention, it is possible for a machine to determine whether an object is stored locally or on another machine of the same family or compatible family.  Furthermore, this naming convention allows a server tomake separate arrangements for the transfer of the referenced object to the local machine.

使用此命名约定，机器可以确定对象是存储在本地还是存储在同一家族或兼容家族的另一台机器上。此外，这种命名约定允许服务器为将引用的对象传输到本地机器做出单独的安排。

This functionality can be extended to transfer material between machines located in the same building, different buildings or different cities.

该功能可以扩展到位于同一建筑物、不同建筑物或不同城市的机器之间传输材料。

The transfer mechanism is separate from the MOS Protocol, which only provides the Fully Qualified MOS ID.  

传输机制与MOS协议是分开的，它只提供完全限定的MOS ID。

Vendors claiming compatibility with Profile 6 must support, at a minimum, automated transfer of objects between machines of the same family within the vendor’s product line.

声称与Profile 6兼容的供应商必须至少支持在供应商产品线内同一家族的机器之间自动传输对象。

## 2.8 Profile 7 – MOS RO/Content List Modification 概要7-MOS RO/内容列表修改

This profile enables a Media Object Server to make changes to the running order in a Newsroom Computer System.

此配置文件使媒体对象服务器能够更改新闻编辑室计算机系统中的运行顺序。

**In addition to support for Profiles 0, 1 and 2, these additional MOS Protocol Messages must be supported for Profile 7:**

**除了对配置文件0、1和2的支持外，配置文件7必须支持这些附加的MOS协议消息:**

```
roReqStoryAction
```

# 3. Media Object Server Protocol Message Definition 媒体对象服务器协议消息定义

In the Structural Outline sections below use of

在下面的结构大纲部分中使用

- “?” specifies optional element “？”指定可选元素
- “+” specifies one or more of the element “+”指定一个或多个元素
- “*”  specifies zero or more of the element “*”指定0个或多个元素

Note: Elements without any of these three special characters are required.

注意:不包含这三个特殊字符的元素是必需的。

Tags enclosed in parenthesis and separated by "|" represent a selection.

The Syntax section shows the definition of non-terminals for this message from the DTD.

括在圆括号内并以“|”分隔的标签表示所选内容。
语法部分显示了来自DTD的此消息的非终结符的定义。

Examples shown are representative of syntax only and do not represent samples from any system.

所示示例仅代表语法，不代表任何系统的示例。

## 3.1 Basic Object Communication 基本对象通信

### 3.1.1 mosAck - Acknowledge MOS Object Description mosAck-MOS对象描述的确认

**Purpose 目的**

mosAck is the acknowledgement response to various types of messages.

mosAck是对各种类型消息的确认响应。

**Response 响应**

None – this is a response to various messages.

None -这是对各种消息的响应。

**Port 端口**

MOS Lower Port (10540) - Media Object Metadata

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   mosAck
      objID
      objRev
      status
      statusDescription
```
**Syntax 句法**
```
<!ELEMENT mosAck (objID, objRev, status, statusDescription)>
```
**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>99</messageID>
   <mosAck>
      <objID>M000123</objID>
      <objRev>1</objRev>
      <status>ACK</status>
      <statusDescription></statusDescription>
   </mosAck>
</mos>
```

### 3.1.2 mosObj - MOS Object Description MOS节点描述

**Purpose 目的**

Contains information that describes a unique MOS Object to the NCS. The NCS uses this information to search for and reference the MOS Object.

包含向NCS描述唯一MOS对象的信息。NCS使用这些信息来搜索和引用MOS对象。
```<objGroup>``` tag

No specific values for this element are officially defined.  Definition of values is left to the configuration and agreement of MOS connected equipment.  The intended use is for site configuration of a limited number of locally named storage folders in the NCS or MOS, such as “ControlA”, “ControlB” , “Raw”, “Finished”, etc.  For editorially descriptive “category” information, it is suggested that the ```<mosExternalMetadata>``` block be used.

此元素没有正式定义的特定值。值的定义留给MOS连接设备的配置和协议。预期用途是用于NCS或MOS中有限数量的本地命名存储文件夹的站点配置，如“ControlA”、“ControlB”、“Raw”、“Finished”等。对于编辑描述性的“类别”信息，建议使用```<mosExternalMetadata>```块。

**External Metadata Block 外部元数据块**

This data block can appear in several messages as a mechanism for transporting additional metadata, independent of schema or DTD.  When found within the mosObj message, this block carries data defined external to the MOS Protocol.

该数据块可以作为传输附加元数据的机制出现在多个消息中，与模式或DTD无关。当在mosObj消息中发现时，这个块携带在MOS协议外部定义的数据。
External Metadata ```<mosScope>``` tag 外部元数据```<mosScope>```标签

The value of the ```<mosScope>``` tag implies through what production processes this information will travel.

```<mosScope>```标签的值表示该信息将通过哪些生产流程传播。
 
A scope of “OBJECT” implies this information is generally descriptive of the object and appropriate for queries.  The metadata will not be forwarded into Stories or Playlists.

“OBJECT”的范围意味着该信息通常是对象的描述性信息，适合于查询。元数据不会被转发到故事或播放列表。
 
A scope of “STORY” suggests this information may determine how the Object is to be applied in a Story.  For instance, Intellectual Property Management.  This information will be forwarded with the contents of a Story.

“故事”的范围表明该信息可能决定对象如何应用于故事中。例如，知识产权管理。此信息将与故事的内容一起转发。
 
A scope of “PLAYLIST” suggests this information is specific to describing how the Object is to be published, rendered, or played to air and thus, will be included in the ```<roCreate>``` Play List Construction and ```<roStorySend>``` messages.

“PLAYLIST”的作用域表明该信息特定于描述对象如何被发布、渲染或播放到空中，因此，将包含在```<roCreate>```播放列表构造和```<roStorySend>```消息中。
 
Scope allows systems to, optionally, roughly filter external metadata and selectively apply it to different production processes and outputs.  Specifically, it is neither advisable nor efficient to send large amounts of inappropriate metadata to the Playlist in ```<roCreate>``` messages. In addition to these blocks of data being potentially very large, the Media Object Server is, presumably, already aware of this data.

作用域允许系统选择性地粗略过滤外部元数据，并有选择地将其应用于不同的生产流程和输出。具体来说，在```<roCreate>```消息中将大量不适当的元数据发送到播放列表中既不明智也不有效。除了这些数据块可能非常大之外，媒体对象服务器可能已经知道这些数据。

**Response 响应**

mosAck 

**Port 端口**

MOS Lower Port (10540) - Media Object Metadata 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   mosObj
      objID
      objSlug
      mosAbstract?
      objGroup?
      objType
      objTB
      objRev
      objDur
      status
      objAir
      objpaths?
         objPath*
         objProxyPath*
         objMetadataPath
      createdBy
      created
      changedBy
      changed
      description
         (p | em | tab)* 
      mosExternalMetadata*
         mosScope?
         mosSchema
         mosPayload
```

**Syntax 句法**

```
<!ELEMENT mosObj (objID, objSlug, mosAbstract?, objGroup?, objType, objTB, objRev, objDur, status, objAir, objPaths?, createdBy, created, changedBy, changed, description, mosExternalMetadata*)> 
<!ELEMENT description (#PCDATA | p | em | tab)*>
<!ELEMENT p (#PCDATA | em | tab)*>
<!ELEMENT mosExternalMetadata (mosScope?, mosSchema, mosPayload)>
<!ELEMENT mosScope (#PCDATA)>
<!ELEMENT objPaths (objPath*, objProxyPath*, objMetadataPath*)>
<!ELEMENT mosSchema (#PCDATA)>
<!ELEMENT mosPayload ANY>
<!ELEMENT messageID (#PCDATA)>
<!ELEMENT objPath (#PCDATA)>
<!ELEMENT objProxyPath (#PCDATA)>
<!ELEMENT objMetadataPath (#PCDATA)>
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>34</messageID>
   <mosObj>
      <objID>M000123</objID>
      <objSlug>Hotel Fire</objSlug>
      <mosAbstract>
         <b>Hotel Fire</b>
         <em>vo</em>
          :30
      
      </mosAbstract>
      <objGroup>Show 7</objGroup>
      <objType>VIDEO</objType>
      <objTB>59.94</objTB>
      <objRev>1</objRev>
      <objDur>1800</objDur>
      <status>NEW</status>
      <objAir>READY</objAir>
      <objPaths>
         <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
         <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
         <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.xml</objMetadataPath>
      </objPaths>
      <createdBy>Chris</createdBy>
      <created>2009-10-31T23:39:12</created>
      <changedBy>Chris</changedBy>
      <changed>2009-10-31T23:39:12</changed>
      <description>
         <p>
            Exterior footage of 
            
            <em>Baley Park Hotel</em>
             on fire with natural sound. Trucks are visible for the first portion of the clip. 
            
            <em>CG locator at 0:04 and duration 0:05, Baley Park Hotel.</em>
         </p>
         <p>
            <tab/>
            Cuts to view of fire personnel exiting hotel lobby and cleaning up after the fire is out.
         
         </p>
         <p>
            <em>Clip has been doubled for pad on voice over.</em>
         </p>
      </description>
      <mosExternalMetadata>
         <mosScope>STORY</mosScope>
         <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
         <mosPayload>
            <Owner>SHOLMES</Owner>
            <ModTime>20010308142001</ModTime>
            <mediaTime>0</mediaTime>
            <TextTime>278</TextTime>
            <ModBy>LJOHNSTON</ModBy>
            <Approved>0</Approved>
            <Creator>SHOLMES</Creator>
         </mosPayload>
      </mosExternalMetadata>
   </mosObj>
</mos>
```

### 3.1.3 mosReqObj - Request Object Description 请求对象描述

**Purpose 目的**

Message used by the NCS to request the description of an object. 

NCS用来请求对象描述的消息。

**Response 响应**

mosObj - if objID is found 如果找到objID

mosAck - otherwise 否则，不然

**Port 端口**
MOS Lower Port (10540) - Media Object Metadata 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   mosReqObj
      objID
```

**Syntax 句法**
``` 
<!ELEMENT mosReqObj (objID)>
```
**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>654</messageID>
   <mosReqObj>
      <objID>M000123</objID>
   </mosReqObj>
</mos>
```

## 3.2 Object Resynchronization/Rediscovery 对象再同步/重新发现

### 3.2.1 mosReqAll - Request All Object Data from MOS 向MOS请求所有对象数据

**Purpose 目的**

Method for the NCS to request the MOS to send it a mosObj message for every Object in the MOS. Pause, when greater than zero, indicates the number of seconds to pause between individual mosObj messages.  Pause of zero indicates that all objects will be sent using the mosListAll message..

方法，NCS请求MOS为MOS中的每个对象发送mosObj消息。Pause大于0时，表示在单个mosObj消息之间暂停的秒数。暂停0表示所有对象都将使用mosListAll消息发送。

**Response 响应**

mosAck - which then initiates one of the following:然后启动以下操作之一
 
mosListAll - if pause = 0
mosObj - if pause > 0

**Port 端口**
MOS Lower Port (10540) - Media Object Metadata

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   mosReqAll
      pause
```

**Syntax 句法**
```
<!ELEMENT mosReqAll (pause)>
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>234</messageID>
   <mosReqAll>
      <pause>0</pause>
   </mosReqAll>
</mos>
```

### 3.2.2 mosListAll - Listing of All Object Data from MOS 从MOS中列出所有对象数据

**Purpose 目的**

Send MOS object descriptions  in a format similar to mosObj messages from the MOS to the NCS.   mosListAll is initiated by a properly Ack’d mosReqAll message from the NCS.

将MOS对象描述以类似于MOS向NCS发送mosObj消息的格式发送。mosListAll由来自NCS的正确Ack的mosReqAll消息发起。 

**Response 响应**

mosAck 

**Port 端口**

MOS Lower Port (10540) - Media Object Metadata

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   mosListAll
      mosObj*
         objID
         objSlug
         mosAbstract?
         objGroup?
         objType
         objTB
         objRev
         objDur
         status
         objAir
         objPaths?
            objPath*
            objProxyPath*
            objMetadataPath
         createdBy
         created
         changedBy
         changed
         description
            (p | em | tab)* 
         mosExternalMetadata*
            mosScope?
            mosSchema
         mosPayload 
```

**Syntax 句法**
```
<!ELEMENT mosListAll (mosObj*)>
<!ELEMENT mosObj (objID, objSlug, mosAbstract?, objGroup?, objType, objTB, objRev, objDur, status, objAir, objPaths?, createdBy, created, changedBy, changed, description, mosExternalMetadata*)> 
<!ELEMENT description (#PCDATA | p | em | tab)*>
<!ELEMENT p (#PCDATA | em | tab)*>
<!ELEMENT mosExternalMetadata (mosScope?, mosSchema, mosPayload)>
<!ELEMENT mosScope (object | story | playlist)>
<!ELEMENT mosSchema (#PCDATA)>
<!ELEMENT mosPayload ANY>
<!ELEMENT messageID (#PCDATA)>
<!ELEMENT objPaths (objPath*, objProxyPath*, objMetadataPath)> 
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>2010</messageID>
   <mosListAll>
      <mosObj>
         <objID>M000123</objID>
         <objSlug>HOTEL FIRE</objSlug>
         <objPaths>
            <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
            <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
            <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.xml</objMetadataPath>
         </objPaths>
         <createdBy>Chris</createdBy>
         <created>2009-10-31T23:39:12</created>
         <changedBy>Chris</changedBy>
         <changed>2009-11-01T14:35:55</changed>
         <description>
            <p>                        
               Exterior footage of 
                          
               <em>Baley Park Hotel</em>
                          
                on fire with natural sound. Trucks are visible for the first portion of the clip.          
                          
               <em>CG locator at 0:04 and duration 0:05, Baley Park Hotel.</em>
            </p>
            <p>
               <tab/>
                          
               Cuts to view of fire personnel exiting hotel lobby and cleaning up after the fire is out.
                   
            </p>
            <p>
               <em>Clip has been doubled for pad on voice over.</em>
            </p>
         </description>
      </mosObj>
      <mosObj>
         <objID>M000224</objID>
         <objSlug>COLSTAT MURDER:VO</objSlug>
         <objType>VIDEO</objType>
         <objTB>59.94<objTB>
         <objRev>4</objRev>
         <objDur>800</objDur>
         <status>UPDATED</status>
         <objAir>READY</objAir>
         <objPaths>
            <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
            <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
            <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.xml</objMetadataPath>
         </objPaths>
         <createdBy>Phil</createdBy>
         <created>2009-11-01T15:19:01</created>
         <changedBy>Chris</changedBy>
         <changed>2009-11-01T15:21:15</changed>
         <description>VOICE OVER MATERIAL OF COLSTAT MURDER SITES SHOT ON 1-NOV.</description>
         <mosExternalMetadata>
            <mosScope>STORY</mosScope>
            <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
            <mosPayload>
               <Owner>SHOLMES</Owner>
               <ModTime>20010308142001</ModTime>
               <mediaTime>0</mediaTime>
               <TextTime>278</TextTime>
               <ModBy>LJOHNSTON</ModBy>
               <Approved>0</Approved>
               <Creator>SHOLMES</Creator>
            </mosPayload>
         </mosExternalMetadata>
      </mosObj>
   </mosListAll>
</mos>
```
mosReqObjList family of messages

**Purpose 目的**
To retrieve only selected object descriptions from a MOS.

**Port 端口**
10542

**Communication Type**
NCS SERVER to MOS and NCS CLIENT to MOS
 
Messages in this family
mosReqSearchableSchema
mosListSearchableSchema
mosReqObjList
mosObjList
 
Workflow
1) NCS sends a ```<mosReqSearchableSchema>``` message to the MOS.  

NCS向MOS发送```<mosReqSearchableSchema>```消息。
 
2) MOS responds with a ```<mosListSearchableSchema>``` message.

MOS返回```<mosListSearchableSchema>```消息。
 
3) NCS can then perform a query by sending a ```<mosReqObjList>``` message, using one or both of the Search Options below 

然后，NCS可以使用下面的一个或两个搜索选项，通过发送```<mosReqObjList>```消息来执行查询
 
a) Search Method #1 (Simple):  Perform a general search based on the textual content of the ```<generalSearch>``` field.  The following six examples illustrate valid values for this field. 

搜索方法#1(简单):基于```<generalSearch>```字段的文本内容执行通用搜索。下面的六个例子说明了这个字段的有效值。

```
<generalSearch>man</generalSearch>
<generalSearch>man dog</generalSearch>
<generalSearch>man and dog</generalSearch>
<generalSearch>man not dog</generalSearch>
<generalSearch>man or dog</generalSearch>
<generalSearch>man and dog not poodle</generalSearch>
```

Note: only one ```<generalSearch>``` tag is allowed per message

The simple method will search all default fields in the MOS database, as defined by the MOS vendor. Only one ```<generalSearch>``` field may be present.
simple方法将搜索MOS数据库中由MOS供应商定义的所有默认字段。只有一个```<generalSearch>```字段可以存在。

b) Search Method #2 (Complex):  Perform a specific query based on the value of selected external metadata (MEM) fields.  These queries are wrapped in the ```<searchGroup>``` tag.  The ```<searchGroup>``` structure can be used with or without,```<generalSearch>```, as in Method #1.  The following is a valid example:

搜索方法#2(复杂):根据选定的外部元数据(MEM)字段的值执行特定的查询。这些查询包装在```<searchGroup>```标记中。```<searchGroup>```结构可以使用，也可以不使用```<generalSearch>```，如方法#1所示。下面是一个有效的例子:

```
<searchGroup>
   <searchField XPath="/Presenter [. =’Bob’]" sortByOrder="1"/>
   <searchField XPath="/Slug [.=’Dog Abuse’]"/>
   <searchField XPath="/Video/Length [.&gt;60 AND &lt;120]" sortByOrder="2" sortType="DESCENDING"/>
   <searchField XPath="Producer [.!=’Susan’]" sortByOrder="3"/>
</searchGroup>
<searchGroup>
   <searchField XPath="/Presenter [. =’Jennifer’]" sortByOrder="1"/>
   <searchField XPath="/Slug [.=’Big Mice in City’]"/>
   <searchField XPath="/Video/Length [.&gt;60 AND &lt;120]" sortByOrder="2" sortType="DESCENDING"/>
   <searchField XPath="Producer [.!=’Susan’]" sortByOrder="3"/>
</searchGroup>       
```

Multiple ```<searchGroup>``` structures are logically “OR”ed with each other.
多个```<searchGroup>```结构在逻辑上相互“或”连接。
 
 The attributes included in each ```<searchField>``` tag were derived from the schema returned in the initial ```<mosListSearchableSchema>``` message. 

每个```<searchField>```标签中包含的属性都是从最初的```<mosListSearchableSchema>```消息中返回的模式派生出来的。
 
mosSchema must be an HTTP pointer to a valid schema.  This schema is passed to the NCS by the MOS via the ```<mosListSearchableSchema>``` message.

mosSchema必须是一个指向有效模式的HTTP指针。该模式由MOS通过```<mosListSearchableSchema>```消息传递给NCS。
 
Note:  The schema must be valid XML.
 
searchField must contain an XPath statement which conforms to a subset of the W3C XPath 1.0 specification. The specification can be found here:  http://www.w3.org/TR/xpath

searchField必须包含符合W3C XPath 1.0规范的一个子集的XPath语句。规范可以在这里找到:http://www.w3.org/TR/xpath
 
Minimum implementations must support Basic XPath Expressions needed to process Abbreviated Syntax for Location Paths with Location Steps that may contain Predicates with Operators “and”, “or”, “<”, ”>”, “>=”, “<=”, “=”, “!=”, and the following functions:

最小实现必须支持基本XPath表达式，用于处理位置路径的缩写语法，这些位置步骤可能包含带有" and "， " or "， " < "， " > "， " >= "， " <= "， " = "， " != "，以及下列函数:
 
1. String Functions
Function	Parameters	Return Type	Description
String	object?	String	Converts to string
 
2. Number Functions
Function	Parameters	Return Type	Description
Number	object?	Number	Converts to a number
 
3. Boolean Functions
Function	Parameters	Return Type	Description
Boolean	object	Boolean	Converts to a boolean value
False	 	Boolean	Returns false
Not	boolean	Boolean	Inverts a boolean value
True	 	Boolean	Returns true

XPath search requests are assumed to be case sensitive.

假设XPath搜索请求是区分大小写的。

Rules on Sorting are as follows: 排列顺序如下：

- All fields of the same name have to have the same sortByOrder and sortType attributes for the same fieldname.  This is why /Presenter is the same in the first searchGroup as it is in the second.

相同名称的所有字段必须具有相同的sortByOrder和sortType属性。这就是为什么/Presenter在第一个搜索组和第二个搜索组中是一样的。

- No two unlike fields can share the same sort order.  Presenter can not be sortByOrder = 1 in the same request as Producer having a sortByOrder = 1.

两个不同的字段不能共享相同的排序顺序。Presenter和Producer不能在同一个请求中sortByOrder = 1。

- The MOS determines sorting rules according to the natural language of the MOS System Environment 

MOS按照MOS系统环境的自然语言确定排序规则

1. ```<searchField>```’s within the same ```<searchGroup>``` are logically joined (AND’ed).

同一个```<searchGroup>```中的```<searchField>```逻辑连接(AND ' ed)。

2. Multiple ```<searchGroup>```’s are allowed.  Each ```<searchGroup>``` is logically “OR”ed with the others.

允许有多个```<searchGroup>```。每个```<searchGroup>```在逻辑上与其他组“或”相连。

3. A maximum of six ```<searchGroup>``` structures is recommended.

建议不超过6个```<searchGroup>```结构体。

4. The MOS returns a list of ```<mosObj>``` messages, encapsulated in the ```<mosObjList>``` message, to the NCS.  The number and sequence of these messages is specified by the NCS.

MOS向NCS返回一个```<mosObj>```消息的列表，封装在```<mosObjList>```消息中。这些消息的数目和顺序由NCS指定。

5. The NCS can handle the returned ```<mosObj>``` messages as normal, meaning the ```<objID>```s they hold can be validly used with ActiveX controls, within item references, and with playlist construction, etc.

NCS可以正常处理返回的```<mosObj>```消息，这意味着它们持有的```<objID>```s可以有效地与ActiveX控件、项目引用和播放列表构造等一起使用。

Note:  Use of the ```<mosReqObjList>``` group of messages between NCS SERVER   MOS and NCS CLIENT  MOS should take place on port 10542. Because of the potential for this family of messages to generate large amounts of network traffic and consume application bandwidth, this message has been assigned a separate and specific port in order to minimize potential impact on mission critical operations taking place on ports 10540 and 10541.  Other future messages may also share port 10542.

注意:NCS服务器MOS和NCS客户MOS之间的```<mosReqObjList>```消息组的使用应该在端口10542上进行。由于该消息族可能产生大量网络流量并消耗应用程序带宽，因此已为该消息分配了一个单独的特定端口，以最大限度地减少对10540和10541端口上发生的关键任务操作的潜在影响。其他未来的消息也可以共享端口10542。

General notes 一般注意事项

Both Search Methods can be used together, in which case the ```<generalSearch>``` is logically joined (AND’ed) with the ```<searchGroup>``` results.  The Simple and Complex methods may also be used separately and independent of each other.

这两种搜索方法可以一起使用，在这种情况下，```<generalSearch>```与```<searchGroup>```结果逻辑连接(和'ed ')。简单方法和复杂方法也可以分别使用，相互独立。

The ```<generalSearch>``` tag must always be present, even if Null.

```<generalSearch>```标记必须始终存在，即使为Null也是如此。

For both methods the NCS can specify the number of search results to return, which is the difference between the integer values of.```<listReturnStart>``` and ```<listReturnEnd>```.  

对于这两种方法，NCS可以指定要返回的搜索结果的数量，即整数之间的差值。```<listReturnStart>```和```<listReturnEnd>```。

The ```<listReturnStart>``` tag must always be present and must always have a value of 1 or greater.

```<listReturnStart>```标记必须始终存在，并且必须始终具有大于或等于1的值。

The ```<ListReturnEnd>``` tag must always be present, but a value is optional.  If a value is present, it must be greater than or equal to ```<listReturnStart>```.

```<ListReturnEnd>```标签必须始终存在，但有一个值是可选的。如果有值，它必须大于等于```<listReturnStart>```。

Omission of a value for ```<listReturnEnd>``` implies that *all* possible search results should be returned. Care should be taken when implementing this option to avoid returning more pointers than is necessary which may overwhelm network or application bandwidth.

```<listReturnEnd>```的省略意味着应该返回* *所有* *可能的搜索结果。在实现该选项时，应注意避免返回的指针超过必要数量，这可能会淹没网络或应用程序带宽。

Paging is supported by supplying chained values for ```<listReturnStart>``` and ```<listReturnEnd>```, e.g. 1-20, 21-40, 41-80.  These values represent requests in the mosReqObjList message.  In the ```<mosObjList>``` message these values indicate the actual number of objects returned.

分页通过为```<listReturnStart>```和```<listReturnEnd>```提供链式值来支持，例如1-20、21-40、41-80。这些值代表了mossreqobjlist消息中的请求。在```<mosObjList>```消息中，这些值表示返回对象的实际数目。

```<listReturnTotal>```applies only to the ```<mosObjList>``` message and this tag is required.  If the value is null, this indicates generally more than one object has been found.  A non zero value indicates the total number of objects which meet the search criteria and can be returned. 

```<listReturnTotal>```仅应用于```<mosObjList>```消息，该标记是必需的。如果该值为null，这通常表明找到了多个对象。非零值表示满足查询条件的可返回对象总数。

A zero value of ```<listReturnTotal>``` indicates no objects were located which meet the search criteria.  In this case the values of ```<listReturnStart>``` and ```<listReturnEnd>``` would also be zero.

```<listReturnTotal>```的值为0表示没有找到满足搜索条件的对象。在这种情况下，```<listReturnStart>```和```<listReturnEnd>```的值也是0。

```<listReturnStatus>``` should contain a human readable status message, of 128 max characters, which indicates the reason for a zero value in ```<listReturnTotal>```.  ```<listReturnStatus>``` can optionally be used to return additional human readable status information when ```<listReturnTotal>``` is a non-zero value.

```<listReturnStatus>```应该包含一个人类可读的状态消息，最大128个字符，它表明了```<listReturnTotal>```中值为0的原因。当```<listReturnTotal>```是非零值时，可以选择使用```<listReturnStatus>```来返回额外的人类可读的状态信息。

Cached searching is enabled by the mandatory use of the ```<queryID>``` field, which is defined as a 128 character ID unique within the scope of the NCS system.  Though the full values of ```<generalSearch>``` and/or ```<searchGroup>```’s must still be supplied in each and every ```<mosReqObjList>``` message, the ```<queryID>``` value provides a short cut for the MOS device, which may choose to buffer the results of first query and then return additional paged requests for the same query from a buffer.

缓存搜索是通过强制使用```<queryID>```字段来启用的，该字段被定义为NCS系统范围内唯一的128字符ID。虽然```<generalSearch>```和/或```<searchGroup>```的完整值仍然必须在每个```<mosReqObjList>```消息中提供，```<queryID>```值为MOS设备提供了一个捷径，它可以选择缓冲第一个查询的结果，然后从缓冲区返回相同查询的其他分页请求。

### 3.2.3 mosReqSearchableSchema

**Purpose 目的**

mosReqSearchable Schema is a mechanism used by the NCS to request the MOS to send a pointer to a schema in which searchable fields are defined by the MOS device.

mosReqSearchable Schema是一种机制，由NCS用来请求MOS发送一个指向Schema的指针，其中可搜索字段由MOS设备定义。

**Port 端口**

10542

**Communication Type**

NCS SERVER to MOS and NCS CLIENT to MOS

**Response 响应**

mosListSearchableSchema

**Structural Outline 结构概述**
```
mos
mosID
   ncsID
   messageID
   mosReqSearchableSchema (username)
```

**Syntax 句法**
```
<!ELEMENT mosReqSearchableSchema EMPTY>
<!ATTLIST mosReqSearchableSchema username CDATA #IMPLIED>
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>9012</messageID>
   <mosReqSearchableSchema username=”jbob”/>
</mos>
```
### 3.2.4  mosListSearchableSchema

**Purpose 目的**
mosListSearchableSchema is a mechanism used by the MOS to send a pointer to a schema in which searchable fields are defined for the NCS device.

mosListSearchableSchema是MOS使用的一种机制，用于发送一个指向模式的指针，其中为NCS设备定义了可搜索字段。

**Port 端口**

10542

**Communication Type**

MOS to NCS SERVER and MOS to NCS CLIENT

**Response 响应**
None – this is a response to mosReqSearchableSchema.
 
**Structural Outline 结构概述**
```
mos
mosID
   ncsID
   messageID
   mosListSearchableSchema (username)
      mosSchema
```
 
**Syntax 句法**
```
<!ELEMENT mosListSearchableSchema (mosSchema)>
<!ATTLIST mosListSearchableSchema username CDATA #IMPLIED>
```
**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>2782</messageID>
   <mosListSearchableSchema username=”jbob”>
      <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
   </mosListSearchableSchema>
</mos>
```
### 3.2.5  mosReqObjList

**Purpose  目的**

mosReqObjList is a mechanism used by a NCS to retrieve only selected object descriptions from a MOS.

mosReqObjList是NCS使用的一种机制，用于从MOS中只检索选定的对象描述。

**Port 端口**

10542

**Communication Type  通讯类型**

NCS SERVER to MOS and NCS CLIENT to MOS

**Response 响应**
mosObjList

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   mosReqObjList (username)
      queryID
      listReturnStart
      listReturnEnd
      generalSearch
      mosSchema
      searchGroup*
         searchField+
            (XPath, sortByOrder, sortType)
```
**Syntax 句法**
```
<!ELEMENT mosReqObjList (queryID, listReturnStart, listReturnEnd, generalSearch, mosSchema, searchGroup*)>
<!ATTLIST mosReqObjList username CDATA #IMPLIED>
<!ELEMENT queryID (#PCDATA)>
<!ELEMENT generalSearch (#PCDATA)>
<!ELEMENT listReturnStart (#PCDATA)>
<!ELEMENT listReturnEnd (#PCDATA)>
<!ELEMENT searchGroup (searchField+)>
<!ELEMENT searchField EMPTY>
<!ATTLIST searchField 
XPath CDATA #REQUIRED
sortByOrder CDATA #IMPLIED
sortType CDATA #IMPLIED
> 
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>6666</messageID>
   <mosReqObjList username=”jbob”>
      <queryID>123439392039393ade0393zdkdls</queryID>
      <listReturnStart>1</listReturnStart>
      <listReturnEnd/>
      <generalSearch>man bites dog</generalSearch>
      <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
      <searchGroup>
         <searchField XPath="/Presenter [. =’Bob’]" sortByOrder="1"/>
         <searchField XPath="/Slug [.=’Dog Abuse’]"/>
         <searchField XPath="/Video/Length [.&gt;60 AND &lt;120]" sortByOrder="2" sortType="DESCENDING"/>
         <searchField XPath="Producer [.!=’Susan’]" sortByOrder="3"/>
      </searchGroup>
      <searchGroup>
         <searchField XPath="/Presenter [. =’Jennifer’]" sortByOrder="1"/>
         <searchField XPath="/Slug [.=’Big Mice in City’]"/>
         <searchField XPath="/Video/Length [.&gt;60 AND &lt;120]" sortByOrder="2" sortType="DESCENDING"/>
         <searchField XPath="Producer [.!=’Susan’]" sortByOrder="3"/>
      </searchGroup>
   </mosReqObjList>
</mos>
```

### 3.2.6  mosObjList

**Purpose 目的**

Returns selected object descriptions from a MOS.

从MOS中返回选定的对象描述。

**Port 端口**
10542

**Communication Type  通讯类型**
MOS to NCS SERVER and MOS to NCS CLIENT

**Response 响应**

None – this is a response to mosReqObjList.

**Structural Outline 结构概述**
```
   mos
      mosID
      ncsID
      messageID
      mosObjList (username)
         queryID
         listReturnStart
         listReturnEnd
         listReturnTotal
         listReturnStatus?
         list?
            mosObj+
```
**Syntax 句法**
```
<!ELEMENT mosObjList (queryID, listReturnStart, listReturnEnd, listReturnTotal, listReturnStatus?, list?)>
<!ATTLIST mosObjList username CDATA #IMPLIED>
<!ELEMENT listReturnTotal (#PCDATA)>
<!ELEMENT listReturnStatus (#PCDATA)>
<!ELEMENT list (mosObj+)>
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>321</messageID>
   <mosObjList username=”jbob”>
      <queryID>A392938329kdakd2039300d0s9l3l9d0bzAQ</queryID>
      <listReturnStart>1</listReturnStart>
      <listReturnEnd>20</listReturnEnd>
      <listReturnTotal>128</listReturnTotal>
      <list>
         <mosObj>
            <objID>M000121</objID>
            <objSlug>Hotel Fire</objSlug>
            <mosAbstract>
               <b>Hotel Fire</b>
               <em>vo</em>
      </mosAbstract>
            <objGroup>Show 7</objGroup>
            <objType>VIDEO</objType>
            <objTB>59.94<objTB>
            <objRev>1</objRev>
            <objDur>1800</objDur>
            <status>NEW</status>
            <objAir>READY</objAir>
       <objPaths>
<objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
   <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
<objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.xml</objMetadataPath>
       </objPaths>
            <createdBy>Chris</createdBy>
            <created>1998-10-31T23:39:12</created>
            <changedBy>Chris</changedBy>
            <changed>1998-10-31T23:39:12</changed>
            <description>
               <p>
 
            Exterior footage of 
 
            <em>Baley Park Hotel</em>
 
             on fire with natural sound. Trucks are visible for the first portion of the clip. 
 
            <em>CG locator at 0:04 and duration 0:05, Baley Park Hotel.</em>
               </p>
               <p>
                  <tab/>
 
            Cuts to view of fire personnel exiting hotel lobby and cleaning up after the fire is out.
 
         </p>
               <p>
                  <em>Clip has been doubled for pad on voice over.</em>
               </p>
            </description>
            <mosExternalMetadata>
               <mosScope>STORY</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <ModTime>20010308142001</ModTime>
                  <mediaTime>0</mediaTime>
                  <TextTime>278</TextTime>
                  <ModBy>LJOHNSTON</ModBy>
                  <Approved>0</Approved>
                  <Creator>SHOLMES</Creator>
               </mosPayload>
            </mosExternalMetadata>
         </mosObj>
         <mosObj>
            <objID>M000122</objID>
            <objSlug>Another Hotel Fire</objSlug>
            <mosAbstract>
               <b>Hotel Fire</b>
               <em>vo</em>
      </mosAbstract>
            <objGroup>Show 7</objGroup>
            <objType>VIDEO</objType>
            <objTB>59.94<objTB>
            <objRev>1</objRev>
            <objDur>1800</objDur>
            <status>NEW</status>
            <objAir>READY</objAir>
<objPaths>
<objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
<objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
<objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.xml</objMetadataPath>
</objPaths>
            <createdBy>Chris</createdBy>
            <created>1998-10-31T23:39:12</created>
            <changedBy>Chris</changedBy>
            <changed>1998-10-31T23:39:12</changed>
            <description>
               <p>
 
            Exterior footage of 
 
            <em>Baley Park Hotel</em>
 
             on fire with natural sound. Trucks are visible for the first portion of the clip. 
 
            <em>CG locator at 0:04 and duration 0:05, Baley Park Hotel.</em>
               </p>
               <p>
                  <tab/>
 
            Cuts to view of fire personnel exiting hotel lobby and cleaning up after the fire is out.
 
         </p>
               <p>
                  <em>Clip has been doubled for pad on voice over.</em>
               </p>
            </description>
            <mosExternalMetadata>
               <mosScope>STORY</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <ModTime>20010308142001</ModTime>
                  <mediaTime>0</mediaTime>
                  <TextTime>278</TextTime>
                  <ModBy>LJOHNSTON</ModBy>
                  <Approved>0</Approved>
                  <Creator>SHOLMES</Creator>
               </mosPayload>
            </mosExternalMetadata>
         </mosObj>
         <mosObj>
            <objID>M000123</objID>
            <objSlug>Yet Another Hotel Fire</objSlug>
            <mosAbstract>
               <b>Hotel Fire</b>
               <em>vo</em>
      </mosAbstract>
            <objGroup>Show 7</objGroup>
            <objType>VIDEO</objType>
            <objTB>59.94<objTB>
            <objRev>1</objRev>
            <objDur>1800</objDur>
            <status>NEW</status>
            <objAir>READY</objAir>
<objPaths>
<objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
<objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
<objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.xml</objMetadataPath>
</objPaths>
            <createdBy>Chris</createdBy>
            <created>1998-10-31T23:39:12</created>
            <changedBy>Chris</changedBy>
            <changed>1998-10-31T23:39:12</changed>
            <description>
               <p>
 
            Exterior footage of 
 
            <em>Baley Park Hotel</em>
 
             on fire with natural sound. Trucks are visible for the first portion of the clip. 
 
            <em>CG locator at 0:04 and duration 0:05, Baley Park Hotel.</em>
               </p>
               <p>
                  <tab/>
 
            Cuts to view of fire personnel exiting hotel lobby and cleaning up after the fire is out.
 
         </p>
               <p>
                  <em>Clip has been doubled for pad on voice over.</em>
               </p>
            </description>
            <mosExternalMetadata>
               <mosScope>STORY</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <ModTime>20010308142001</ModTime>
                  <mediaTime>0</mediaTime>
                  <TextTime>278</TextTime>
                  <ModBy>LJOHNSTON</ModBy>
                  <Approved>0</Approved>
                  <Creator>SHOLMES</Creator>
               </mosPayload>
            </mosExternalMetadata>
         </mosObj>
      </list>
   </mosObjList>
</mos>
```

## 3.3 Object and Item management 对象和项目管理

### 3.3.1 mosObjCreate – MOS Object Create MOS对象创建

**Purpose 目的**

mosObjCreate allows an NCS to request the Media Object Server to create a Media Object with specific metadata associated with it. 

mosObjCreate允许NCS请求媒体对象服务器创建一个与之相关的特定元数据的媒体对象。

**Response 响应**
```
mosAck  (if object can be created then status description = objID)
mosAck  (if object CANNOT be created,  status = NACK and status description =  reason for error)
mosObj
```
**Port 端口**

MOS Lower Port (10540) – MOS Object 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   mosObjCreate
      objSlug
      objGroup?
      objType
      objTB
      objDur?
      time?
      createdBy?
      description?
      mosExternalMetadata*
```
**Syntax 句法**
```
<!ELEMENT mosObjCreate (objSlug, objGroup?, objType, objTB, objDur?, time?, createdBy?, description?, mosExternalMetadata*)>
<!ELEMENT description (#PCDATA | p | em | tab)*>
<!ELEMENT p (#PCDATA | em | tab)*> 
```
**Example 例子**
```
<mos>
   <mosID>videoserver.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>724</messageID>
   <mosObjCreate>
      <objSlug>Hotel Fire</objSlug>
      <objGroup>Show 7</objGroup>
      <objType>VIDEO</objType>
      <objTB>59.94</objTB>
      <objDur>1800</objDur>
      <createdBy>Chris</createdBy>
      <description>
         <p>
            Exterior footage of 
            
            <em>Baley Park Hotel</em>
             on fire with natural sound. Trucks are 
        visible for the first portion of the clip. 
            
            <em>CG locator at 0:04 and duration 0:05, Baley Park 
        Hotel.</em>
         </p>
         <p>
            <tab/>
            Cuts to view of fire personnel exiting hotel lobby and cleaning up after the fire is out.
         
         </p>
         <p>
            <em>Clip has been doubled for pad on voice over.</em>
         </p>
      </description>
      <mosExternalMetadata>
         <mosScope>STORY</mosScope>
         <mosSchema>http://NCSA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
         <mosPayload>
            <Owner>SHOLMES</Owner>
            <ModTime>20010308142001</ModTime>
            <mediaTime>0</mediaTime>
            <TextTime>278</TextTime>
            <ModBy>LJOHNSTON</ModBy>
            <Approved>0</Approved>
            <Creator>SHOLMES</Creator>
         </mosPayload>
      </mosExternalMetadata>
   </mosObjCreate>
</mos>
```

### 3.3.2 mosItemReplace – Replace one Item Reference with another

**Purpose 目的**

This message allows a Media Object Server to replace an Item Reference in a Story with new metadata values and/or additional tags.  The Story must be in a MOS Active PlayList.  Thus, this message is in the “ro” family of messages rather than the “mos,” or lower port, family.  However, this message is initiated by the Media Object Server, rather than the NCS.

此消息允许媒体对象服务器用新的元数据值和/或附加标签替换故事中的项目引用。故事必须在MOS活动播放列表中。因此，该消息属于“ro”消息族，而不是“mos”消息族，即下端口。但是，该消息是由媒体对象服务器发起的，而不是由NCS发起的。

**Behavior 行为**

This message must reference an existing unique Item Reference in a MOS Active PlayList through the values of ncsID, roID, storyID, and itemID.

该消息必须通过ncsID、roID、storyID和itemID的值来引用MOS活动播放列表中已经存在的唯一项。
 
If metadata tags in the mosItemReplace message already exist in the target Item Reference, values within the Item Reference will be replaced by the values in the mosItemReplace message.  

如果mosItemReplace消息中的元数据标签已经存在于目标项引用中，则项目引用中的值将被mosItemReplace消息中的值替换。
 
If the metadata tags do not already exist in the target Item Reference they will be added.

如果元数据标签在目标项引用中不存在，则将添加它们。

If metadata tags exist in the target Item Reference and are not present in the mosItemReplace message, the metadata tags in the target Item Reference should be left intact.

如果元数据标签存在于目标项引用中，而不存在于mosItemReplace消息中，则目标项引用中的元数据标签应该保持完整。

If the intention of the Media Object Server is to remove metadata tag(s) from the target Item Reference, those metadata tag(s) should be included in the mosItemReplace message with a null value.

如果媒体对象服务器的目的是从目标项引用中删除元数据标签，那么这些元数据标签应该包含在mosItemReplace消息中，值为null。
   
If a mosExternalMetadata block is included in the mosItemReplace message, it will replace an existing mosExternalMetadata block only if the values of ```<mosSchema>``` in the two blocks match, and only for the first occurrence of a block with a matching ```<mosSchema>``` tag.  Otherwise the mosExternalMetadata  block will be added to the target Item Reference.

如果mosItemReplace消息中包含了一个mosExternalMetadata块，那么只有当两个块中的```<mosSchema>```值匹配时，它才会替换一个已经存在的mosExternalMetadata块，并且只会替换第一个具有匹配```<mosSchema>```标签的块。否则mosExternalMetadata块将被添加到目标项引用中。
 
If the itemID in the mosItemReplace message does not match an existing itemID in the specified Story then no action will be taken and the mosItemReplace message will be replied to with an roAck message specifying the Item values in the mosItemReplace message and carrying a status value of “NACK.”

如果mosItemReplace消息中的itemID与指定故事中的itemID不匹配，则不会采取任何行动，而是会返回一条roAck消息，其中指定了mosItemReplace消息中的Item值，并携带一个status值“NACK”。

**Response 响应**
roAck

**Subsequent messages 后续消息**

roStoryReplace, roItemReplace, roElementAction – A successful mosItemReplace operation will result in a change to an Item reference embedded in a Story.  This new information must now be placed in associated MOS Playlists.  Any one of the three messages listed will replace the old item reference in the playlist with the newly updated item reference from this Story.

roStoryReplace, roItemReplace, roElementAction -一个成功的mosItemReplace操作将导致对嵌入在Story中的Item引用的更改。这个新信息现在必须放在相关的MOS播放列表中。列出的三条消息中的任何一条都将用这个Story中最新更新的项目引用替换播放列表中的旧项目引用。

roStorySend – A successful mosItemReplace operation will result in a change in the body of a Story.  This change must be sent back out if an roStorySend target has been defined for the RO.

roStorySend -一个成功的mosItemReplace操作将导致一个故事主体的变化。如果已经为RO定义了roStorySend目标，则必须将此更改发送回去。

**Port 端口**
MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    mosItemReplace
        roID
        storyID
        item
            itemID
            itemSlug?
            objID
            mosID
            mosPlugInID?
            mosAbstract?
            objPaths?
                objPath*	
                objProxyPath*
                objMetadataPath
            itemChannel?
            itemEdStart?
            itemEdDur?
            itemUserTimingDur?
            itemTrigger?
            macroIn?
            macroOut?
            mosExternalMetadata*
```
**Syntax 句法**
```
<!ELEMENT mosItemReplace (roID, storyID, item)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosPluginID?, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*>
<!ELEMENT mosExternalMetadata (mosScope?, mosSchema, mosPayload)>
```
**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>9088</messageID>
   <mosItemReplace>
      <roID>5PM</roID>
      <storyID>HOTEL FIRE</storyID>
      <item>
         <itemID>30848</itemID>
         <objID>M000627</objID>
         <mosID>testmos.enps.com</mosID>
         <objPaths>
            <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
            <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
            <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.xml</objMetadataPath>
         </objPaths>
         <itemEdStart>0</itemEdStart>
         <itemEdDur>815</itemEdDur>
         <itemUserTimingDur>310</itemUserTimingDur>
         <macroIn>c01/l04/dve07</macroIn>
         <macroOut>r00</macroOut>
         <mosExternalMetadata>
            <mosScope>PLAYLIST</mosScope>
            <mosSchema>HTTP://VENDOR/MOS/supportedSchemas/vvend280</mosSchema>
            <mosPayload>
               <trigger>837</trigger>
               <key>110</key>
               <fade>17</fade>
               <efxTime>15</efxTime>
            </mosPayload>
         </mosExternalMetadata>
      </item>
   </mosItemReplace>
</mos>
```
### 3.3.3 mosReqObjAction - NCS requests action on MOS object NCS请求对MOS对象进行操作
**Purpose 目的**
mosReqObjAction allows an NCS to request the Media Object Server to create, modify or delete a media object.  This is a request only.  A NACK response is perfectly valid and must be anticipated.  It is possible that an ACK may never be returned to the MOS.

mosReqObjAction允许NCS请求媒体对象服务器来创建、修改或删除媒体对象。这只是一个请求。NACK响应是完全有效的，必须预料到。有可能ACK永远不会返回给MOS。

Action	“operation” attribute	“objID” attribute
Create an Object	“NEW”	Attribute not used (should be omitted)
Modify an Object	“UPDATE”	objID of the referenced Object
Delete an Object	“DELETE”	objID of the referenced Object

A “NEW” operation creates a “placeholder” Object that has no media.

“NEW”操作会创建一个没有介质的“placeholder”对象。

An “UPDATE” operation provides new metadata values for an existing Object. The intent is that the specified values will replace the corresponding Object values. The Media Object Server will merge in any mosExternalMetadata blocks as described in the mosItemReplace message.

“UPDATE”操作为现有对象提供新的元数据值。其目的是指定的值将替换对应的Object值。媒体对象服务器将合并在mosItemReplace消息中描述的任何mosExternalMetadata块中。

A “DELETE” operation will delete an existing Object from the Media Object Server inventory.

“删除”操作将从媒体对象服务器目录中删除一个现有的对象。

The NCS must not expect an “UPDATE” operation to succeed if it contains new values for objType, objTB, or objDur and the Object already has actual media.

如果包含objType、objTB或objDur的新值，并且对象已经有实际媒体，则NCS不能期望“更新”操作成功。

A Media Object Server may choose to report an action as successful even when it does not fulfil the entire request. For instance, the NCS might send an “UPDATE” operation containing new objSlug and objType values. If the Object already has media, the Media Object Server may change its objSlug value but leave its objType value unchanged. In that case, the Media Object Server may respond with an ACK whose status description indicates that some but not all values changed.

媒体对象服务器可以选择报告一个动作成功，即使它没有完成整个请求。例如，NCS可能会发送一个包含新的objSlug和objType值的“UPDATE”操作。如果对象已经有媒体，媒体对象服务器可以改变它的objSlug值，但保持它的objType值不变。在这种情况下，媒体对象服务器可能会响应一个ACK，其状态描述表明部分但不是全部值已更改。

**Response 响应**
mosAck

If the specified action cannot be completed, the status is NACK and the status description will define the error.

如果指定的操作无法完成，则状态为NACK，状态描述将定义错误。
 
If the specified action is successfully completed, the message will take one of three forms:

如果指定的操作成功完成，则消息将采用以下三种形式之一:

1. If the action is “NEW,” the status description will be the objID. 

如果动作是“NEW”，状态描述将是objID。

2. If the action is “UPDATE,” the status decription may be any additional information the Media Object Server wants to send. See the example above.

如果操作是“UPDATE”，状态描述可能是媒体对象服务器想要发送的任何附加信息。参见上面的例子。

3. If the action is “DELETE,” the status description may include any additional information the Media Object Server wants to send. 

如果操作是“DELETE”，状态描述可以包含媒体对象服务器想要发送的任何附加信息。

**Subsequent messages 后续消息**

If the specified action is successfully completed, the MOS will subsequently send a mosObj message. It will take one of three forms:

如果操作成功完成，则MOS会发送mosObj消息。它有三种形式:

1. If the action is “NEW,” the status will be “NEW.” 

如果action是“NEW”，那么status就是“NEW”。

2. If the action is “UPDATE,” the status will be “UPDATED.” 

如果操作是“UPDATE”，状态将是“UPDATED”。

3. If the action is “DELETE,” the status will be “DELETED.”

如果操作是“DELETE”，状态将是“DELETED”。

**Port 端口**

MOS Lower Port (10540) – MOS Object 

**Structural Outline 结构描述**
```
  mos
  mosID
  ncsID
  messageID
  mosReqObjAction  (operation = {NEW, UPDATE, DELETE} objID={x})
    objSlug?
    mosAbstract?
    objGroup?
    objType?
    objTB?
    objDur?
    time?
    createdBy?
    changedBy?
    changed?
    descriptiondescription?
    mosExternalMetadata*
```

**Syntax 句法**
```
<!ELEMENT mosReqObjAction (objSlug?, mosAbstract?, objGroup?, objType?, objTB?, objDur?, time?, createdBy?, changedBy?, changed?, description?, mosExternalMetadata*)>
<!ELEMENT description (#PCDATA | p | em | tab)*>
<!ELEMENT p (#PCDATA | em | tab)*> 
<!ATTLIST mosReqObjAction
		operation CDATA #REQUIRED
		objID CDATA #IMPLIED
> 
```

**Example  - Create创造**
```
<mos>
   <mosID>videoserver.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>724</messageID>
   <mosReqObjAction operation=”NEW” >
      <objSlug>Hotel Fire</objSlug>
      <objGroup>Show 7</objGroup>
      <objType>VIDEO</objType>
      <objTB>59.94</objTB>
      <objDur>1800</objDur>
      <createdBy>Chris</createdBy>
      <description>
         <p>
            Exterior footage of 
            
            <em>Baley Park Hotel</em>
             on fire with natural sound. Trucks are 
        visible for the first portion of the clip. 
            
            <em>CG locator at 0:04 and duration 0:05, Baley Park 
        Hotel.</em>
         </p>
         <p>
            <tab/>
            Cuts to view of fire personnel exiting hotel lobby and cleaning up after the fire is out.
         
         </p>
         <p>
            <em>Clip has been doubled for pad on voice over.</em>
         </p>
      </description>
      <mosExternalMetadata>
         <mosScope>STORY</mosScope>
         <mosSchema>http://NCSA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
         <mosPayload>
            <Owner>SHOLMES</Owner>
            <ModTime>20010308142001</ModTime>
            <mediaTime>0</mediaTime>
            <TextTime>278</TextTime>
            <ModBy>LJOHNSTON</ModBy>
            <Approved>0</Approved>
            <Creator>SHOLMES</Creator>
         </mosPayload>
      </mosExternalMetadata>
   </mosReqObjAction>
</mos>
```

**Example - Modify修改**
```
<mos>
   <mosID>videoserver.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>724</messageID>
   <mosReqObjAction operation=”UPDATE” objID=”1EFA3009233F8329C1”>
      <objSlug>Hotel Fire</objSlug>
      <objGroup>Show 7</objGroup>
      <objType>VIDEO</objType>
      <objTB>59.94</objTB>
      <objDur>1800</objDur>
      <createdBy>Chris</createdBy>
      <description>
         <p>
            Exterior footage of 
            
            <em>Baley Park Hotel</em>
             on fire with natural sound. Trucks are 
        visible for the first portion of the clip. 
            
            <em>CG locator at 0:04 and duration 0:05, Baley Park 
        Hotel.</em>
         </p>
         <p>
            <tab/>
            Cuts to view of fire personnel exiting hotel lobby and cleaning up after the fire is out.
         
         </p>
         <p>
            <em>Clip has been doubled for pad on voice over.</em>
         </p>
      </description>
      <mosExternalMetadata>
         <mosScope>STORY</mosScope>
         <mosSchema>http://NCSA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
         <mosPayload>
            <Owner>SHOLMES</Owner>
            <ModTime>20010308142001</ModTime>
            <mediaTime>0</mediaTime>
            <TextTime>278</TextTime>
            <ModBy>LJOHNSTON</ModBy>
            <Approved>0</Approved>
            <Creator>SHOLMES</Creator>
         </mosPayload>
      </mosExternalMetadata>
   </mosReqObjAction>
</mos>
```

**Example - Delete删除**
```
<mos>
   <mosID>videoserver.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>724</messageID>
   <mosReqObjAction operation=”DELETE” objID=”1EFA3009233F8329C1”></mosReqObjAction>
</mos>
```
## ro (Running Order) family of messages 串联单消息簇

## 3.4 ro Playlist Construction 播放列表构建

### 3.4.1 roAck - Acknowledge Running Order 确认运行顺序

**Purpose 目的**

roAck is the MOS response to receipt of any Running Order command. The response may contain the status for one or more Items in a Running Order. This is useful when the roAck is in response to a roCreate or roReplace command.

roAck是MOS对任何运行命令的响应。响应可能包含运行顺序中一个或多个项的状态。当roAck响应roCreate或roReplace命令时，这很有用。

**Response 响应**

None

**Port 端口**
MOS Upper Port (10541) - Running Order

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID 
    roAck
       roID
       roStatus
        (storyID, itemID, objID, itemChannel?, status)*
```
**Syntax 句法**
``` 
<!ELEMENT roAck (roID, roStatus, (storyID, itemID, objID, itemChannel?, status)*)>
```
**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>23569</messageID>
   <roAck>
      <roID>96857485</roID>
      <roStatus>Unknown object M000133</roStatus>
      <storyID>5983A501:0049B924:8390EF2B</storyID>
      <itemID>0</itemID>
      <objID>M000224</objID>
      <status>LOADED</status>
      <storyID>3854737F:0003A34D:983A0B28</storyID>
      <itemID>0</itemID>
      <objID>M000133</objID>
      <itemChannel>A</itemChannel>
      <status>UNKNOWN</status>
   </roAck>
</mos>
```

### 3.4.2 roCreate - Create Running Order 
**Purpose 目的**
Message from the NCS to the MOS that defines a new Running Order. 

从NCS到MOS的消息，定义了一个新的运行顺序。

**Response 响应**
roAck 

**Port 端口**
MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roCreate
       roID
       roSlug
       roChannel?
       roEdStart?
       roEdDur?
       roTrigger?
       macroIn?
       macroOut?
       mosExternalMetadata*
       story*
         storyID
         storySlug?
         storyNum?
         mosExternalMetadata*
         item*
             itemID
             itemSlug?
             objID
             mosID
  mosAbstract?
  objPaths?
       objPath*
       objProxyPath*
       objMetadataPath
             itemChannel?
             itemEdStart?
             itemEdDur?
  itemUserTimingDur?
             itemTrigger?
             macroIn?
             macroOut?
             mosExternalMetadata*
```
**Syntax 句法**
```
<!ELEMENT roCreate (roID, roSlug, roChannel?, roEdStart?, roEdDur?, roTrigger?, macroIn?, macroOut?, mosExternalMetadata*, story*)>
<!ELEMENT story (storyID, storySlug?, storyNum?, mosExternalMetadata*,  item*)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
```
**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>30334</messageID>
   <roCreate>
      <roID>96857485</roID>
      <roSlug>5PM RUNDOWN</roSlug>
      <roEdStart>2009-04-17T17:02:00</roEdStart>
      <roEdDur>00:58:25</roEdDur>
      <story>
         <storyID>5983A501:0049B924:8390EF2B</storyID>
         <storySlug>COLSTAT MURDER</storySlug>
         <storyNum>A5</storyNum>
         <item>
            <itemID>0</itemID>
            <itemSlug>COLSTAT MURDER:VO</itemSlug>
            <objID>M000224</objID>
            <mosID>testmos.enps.com</mosID>
            <objPaths>
               <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
               <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
               <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.xml</objMetadataPath>
            </objPaths>
            <itemEdDur>645</itemEdDur>
            <itemUserTimingDur>310</itemUserTimingDur>
            <itemTrigger>CHAINED</itemTrigger>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
         </item>
      </story>
      <story>
         <storyID>3854737F:0003A34D:983A0B28</storyID>
         <storySlug>AIRLINE INSPECTIONS</storySlug>
         <storyNum>A6</storyNum>
         <item>
            <itemID>0</itemID>
            <objID>M000133</objID>
            <mosID>testmos.enps.com</mosID>
            <itemEdStart>55</itemEdStart>
            <itemEdDur>310</itemEdDur>
            <itemUserTimingDur>200</itemUserTimingDur>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
         </item>
      </story>
   </roCreate>
</mos>
```

### 3.4.3 roReplace - Replace Running Order 更换运行顺序

**Purpose 目的**

Replaces an existing Running Order definition in the MOS with another one sent from the NCS. 

用NCS发送的另一个运行订单定义替换MOS中的现有运行订单定义。

**Response 响应**

roAck 

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roReplace
      roID
      roSlug
      roChannel?
      roEdStart?
      roEdDur?
      roTrigger?
      macroIn?
      macroOut?
      mosExternalMetadata*
      story*
         storyID
         storySlug?
         storyNum?
         mosExternalMetadata*
         item*
            itemID
            itemSlug?
            objID
            mosID
            mosAbstract?
            objPaths?
               objPath*
               objProxyPath*
               objMetadataPath
            itemChannel?
            itemEdStart?
            itemEdDur?
            itemUserTimingDur?
            itemTrigger?
            macroIn?
            macroOut?
            mosExternalMetadata*
```
**Syntax 句法**
```
<!ELEMENT roReplace (roID, roSlug, roChannel?, roEdStart?, roEdDur?, roTrigger?, macroIn?, macroOut?, mosExternalMetadata*, story*)>
<!ELEMENT story (storyID, storySlug?, storyNum?, mosExternalMetadata*,  item*)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
```
**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>2345</messageID>
   <roReplace>
      <roID>96857485</roID>
      <roSlug>5PM RUNDOWN</roSlug>
      <story>
         <storyID>5983A501:0049B924:8390EF2B</storyID>
         <storySlug>COLSTAT MURDER</storySlug>
         <storyNum>A1</storyNum>
         <item>
            <itemID>0</itemID>
            <itemSlug>COLSTAT MURDER:VO</itemSlug>
            <objID>M000224</objID>
            <mosID>testmos.enps.com</mosID>
            <objPaths>
               <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
               <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
               <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.xml</objMetadataPath>
            </objPaths>
            <itemEdDur>645</itemEdDur>
            <itemUserTimingDur>310</itemUserTimingDur>
            <itemTrigger>CHAINED</itemTrigger>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
         </item>
      </story>
      <story>
         <storyID>3852737F:0013A64D:923A0B28</storyID>
         <storySlug>AIRLINE SAFETY</storySlug>
         <storyNum>A2</storyNum>
         <item>
            <itemID>0</itemID>
            <objID>M000295</objID>
            <mosID>testmos.enps.com</mosID>
            <itemEdStart>500</itemEdStart>
            <itemEdDur>600</itemEdDur>
            <itemUserTimingDur>310</itemUserTimingDur>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
         </item>
      </story>
   </roReplace>
</mos>
```

### 3.4.4 roMetadataReplace – Replace RO metadata without deleting the RO structure 替换RO元数据，不删除RO结构

**Purpose 目的**
The roMetadataReplace message allows metadata associated with a running order to be replaced without deleting the running order and sending the entire running order again.

roMetadataReplace消息允许替换与正在运行的订单相关联的元数据，而无需删除正在运行的订单并再次发送整个正在运行的订单。

**Behavior 例句**

This message must reference an existing running order

此消息必须引用现有的运行顺序

If metadata tags in the roMetadataReplace message already exist in the target 
RO, values within the RO will be replaced by the values in the roMetadataReplace message. 

如果roMetadataReplace消息中的元数据标签已经存在于目标中
RO, RO中的值将被roMetadataReplace消息中的值替换。

If the metadata tags do not already exist in the target RO they will be added.  

如果元数据标签在目标RO中不存在，它们将被添加。

If a mosExternalMetadata block is included in the roMetadataReplace message, it will replace an existing mosExternalMetadata block only if the values of mosSchema in the two blocks match.   Otherwise the mosExternalMetadata block will be added to the target RO.

如果roMetadataReplace消息中包含了一个mosExternalMetadata块，那么只有当两个moschema的值匹配时，它才会替换一个已经存在的mosExternalMetadata块。否则mosExternalMetadata块将被添加到目标RO中。

If the roID in the roMetadataReplace message does not match an existing roID then no action will be taken and the roMetadataReplace message will be replied to with an roAck message which carrying a status value of “NACK.”

如果roMetadataReplace消息中的roID不匹配，则不会执行任何操作，roMetadataReplace消息将返回一个roAck消息，该消息的status值为“NACK”。

**Response 响应**

roAck

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roMetadataReplace
       roID
       roSlug
       roChannel?
       roEdStart?
       roEdDur?
       roTrigger?
       macroIn? 
       macroOut? 
       mosExternalMetadata?
```

**Syntax 句法**
```
<!ELEMENT roMetadataReplace (roID, roSlug, roChannel?, roEdStart?, roEdDur?, roTrigger?, macroIn?, macroOut?, mosExternalMetadata?)>
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>654033</messageID>
   <roMetadataReplace>
      <roID>96857485</roID>
      <roSlug>5PM RUNDOWN</roSlug>
      <roEdStart>2009-04-17T17:02:00</roEdStart>
      <roEdDur>00:58:25</roEdDur>
      <mosExternalMetadata>
         <mosScope>PLAYLIST</mosScope>
         <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
         <mosPayload>
            <Owner>SHOLMES</Owner>
            <transitionMode>2</transitionMode>
            <transitionPoint>463</transitionPoint>
            <source>a</source>
            <destination>b</destination>
         </mosPayload>
      </mosExternalMetadata>
   </roMetadataReplace>
</mos>
```

### 3.4.5 roDelete - Delete Running Order 删除运行清单

**Purpose 目的**

Deletes a Running order in the MOS. 

**Response 响应**

roAck 

**Port 端口**
MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roDelete
       roID
```

**Syntax 语法**
```
<!ELEMENT roDelete (roID)>
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>544</messageID>
   <roDelete>
      <roID>49478285</roID>
   </roDelete>
</mos>
```

## 3.5 ro Synchronization, Discovery and Status ro同步，发现和状态

### 3.5.1 roReq - Request Running Order 请求运行顺序

**Purpose 目的**

Request for a complete build of a Running Order Playlist. 
NOTE:  This message can be used by either NCS or MOS.
A MOS can use this to “resync” its Playlist with the NCS Running Order or to obtain a full description of the Playlist at any time. 
An NCS can use this as a diagnostic tool to check the order of the Playlist constructed in the MOS versus the sequence of Items in the Running Order.

请求运行订单播放列表的完整构建。
注意:此消息可以被NCS或MOS使用。
MOS可以使用它与NCS运行顺序“重新同步”它的播放列表，或者在任何时候获得播放列表的完整描述。
NCS可以将此作为诊断工具来检查MOS中构建的播放列表的顺序与运行顺序中项目的顺序。

**Response 回复**

roList or roAck (roAck is sent with the status value of NACK if the roID is not valid,  or if the Running Order is not available).  
roList或roAck(如果oid无效或运行顺序不可用，roAck与NACK的状态值一起发送)。

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roReq
       roID 
```
**Syntax 语法**

```<!ELEMENT roReq (roID)>```

**Example 示例**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>30761</messageID>
   <roReq>
      <roID>96857485</roID>
   </roReq>
</mos>
```
 
### 3.5.2 roList - List Running Order 列表运行顺序

**Purpose 目的**
A complete build or rebuild of a Running Order Playlist in response to an roReq message.

一个完整的构建或重建的运行顺序播放列表响应一个roReq消息。

**NOTE:**  This message can be sent by either the NCS or MOS A MOS can use this to “resync” its Playlist with the NCS Running Order or to obtain a full description of the Playlist at any time. 
An NCS can use this as a diagnostic tool to check the order of the Playlist constructed in the MOS versus the sequence of Items in the Running Order. 

**注意:** 此消息可以由NCS或MOS发送MOS可以使用它与NCS运行顺序“重新同步”它的播放列表，或者在任何时候获得播放列表的完整描述。
NCS可以将此作为诊断工具来检查MOS中构建的播放列表的顺序与运行顺序中项目的顺序。

**Response 响应**

None 

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roList
      roID
      roSlug
      roChannel?
      roEdStart?
      roEdDur?
      roTrigger?
      macroIn?
      macroOut?
      mosExternalMetadata*
      story*
         storyID
         storySlug?
         storyNum?
         mosExternalMetadata*
         item*
            itemID
            itemSlug?
            objID
            mosID
            mosAbstract?
            objPaths?
               objPath*
               objProxyPath*
               objMetadataPath
            itemChannel?
            itemEdStart?
            itemEdDur?
            itemUserTimingDur?
            itemTrigger?
            macroIn?
            macroOut?
            mosExternalMetadata*
```

**Syntax 语法**
```
<!ELEMENT roList (roID, roSlug, roChannel?, roEdStart?, roEdDur?, roTrigger?, macroIn?, macroOut?, mosExternalMetadata*, story*)>
<!ELEMENT story (storyID, storySlug?, storyNum?, mosExternalMetadata*,  item*)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
```

**Example 示例**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>111</messageID>
   <roList>
   <roID>96857485</roID>
      <roSlug>5PM RUNDOWN</roSlug>
      <story>
         <storyID>5983A501:0049B924:8390EF2B</storyID>
         <storySlug>Colstat Murder</storySlug>
         <storyNum>B10</storyNum>
         <item>
            <itemID>0</itemID>
            <itemSlug>COLSTAT MURDER:VO</itemSlug>
            <objID>M000224</objID>
            <mosID>testmos.enps.com</mosID>
            <objPaths>
               <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
               <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
               <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.wmv</objMetadataPath>
            </objPaths>
            <itemEdDur>645</itemEdDur>
            <itemUserTimingDur>310</itemUserTimingDur>
            <itemTrigger>CHAINED</itemTrigger>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
         </item>
      </story>
      <story>
         <storyID>3854737F:0003A34D:983A0B28</storyID>
         <storySlug>Test MOS</storySlug>
         <storyNum>B11</storyNum>
         <item>
            <itemID>0</itemID>
            <objID>M000133</objID>
            <mosID>testmos.enps.com</mosID>
            <itemEdStart>55</itemEdStart>
            <itemEdDur>310</itemEdDur>
             <itemUserTimingDur>310</itemUserTimingDur>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
         </item>
      </story>
   </roList>
</mos>
```
 
### 3.5.3 roReqAll - Request All Running Order Descriptions 请求所有运行清单描述

**Purpose 目的**

roReqAll is a request for a description of all Running Orders known by a NCS from a MOS. 

roReqAll是一种要求NCS从MOS处获得所有运行订单的描述。

**Response 响应**

roListAll 

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roReqAll 
```
**Syntax 语法**
```
<!ELEMENT roReqAll EMPTY>
```

**Example 示例**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>60543</messageID>
   <roReqAll/>
</mos>
```

### 3.5.4 roListAll - List All Running Order Descriptions 列出所有正在运行的清单描述

**Purpose 目的**

The roListAll message provides a description of all Running Orders known by a NCS to a MOS. 

roListAll消息提供了NCS对MOS已知的所有运行订单的描述。

**Response 响应**

None 

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roListAll
      ro*
       roID
       roSlug?
       roChannel?
       roEdStart?
       roEdDur?
       roTrigger?
       mosExternalMetadata*
```

**Syntax 句法**
```
<!ELEMENT roListAll (ro*)>
<!ELEMENT ro (roID, roSlug?, roChannel?, roEdStart?, roEdDur?, roTrigger?, mosExternalMetadata*)>
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>300045</messageID>
   <roListAll>
      <ro>
         <roID>5PM</roID>
         <roSlug>5PM Rundown</roSlug>
         <roChannel></roChannel>
         <roEdStart>2009-07-11T17:00:00</roEdStart>
         <roEdDur>00:30:00</roEdDur>
         <roTrigger>MANUAL</roTrigger>
         <mosExternalMetadata>
            <mosScope>PLAYLIST</mosScope>
            <mosSchema>http://ncsA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
            <mosPayload>
               <Owner>SHOLMES</Owner>
               <mediaTime>0</mediaTime>
               <TextTime>278</TextTime>
               <ModBy>LJOHNSTON</ModBy>
               <Approved>0</Approved>
               <Creator>SHOLMES</Creator>
            </mosPayload>
         </mosExternalMetadata>
      </ro>
      <ro>
         <roID>6PM</roID>
         <roSlug>6PM Rundown</roSlug>
         <roChannel></roChannel>
         <roEdStart>2009-07-09T18:00:00</roEdStart>
         <roEdDur>00:30:00</roEdDur>
         <roTrigger>MANUAL</roTrigger>
         <mosExternalMetadata>
            <mosScope>PLAYLIST</mosScope>
            <mosSchema>http://ncsA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
            <mosPayload>
               <Owner>SHOLMES</Owner>
               <mediaTime>0</mediaTime>
               <TextTime>350</TextTime>
               <ModBy>BSMITH</ModBy>
               <Approved>1</Approved>
               <Creator>SHOLMES</Creator>
            </mosPayload>
         </mosExternalMetadata>
      </ro>
   </roListAll>
</mos>
```

### 3.5.5 roStat - Status of a MOS Running Order MOS运行顺序的状态

**Purpose 目的**

The roStat provides a method for the MOS to update the NCS on the status of a Play List.  This allows the NCS to reflect the status of the Play List in the NCS Running Order Display. 

roStat为MOS提供了一个更新播放列表状态的方法。这允许NCS在NCS运行顺序显示中反映播放列表的状态。

**Response 响应**

roAck 

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roStat
       roID
       status
       time 
```
**Syntax 语法**
```
<!ELEMENT roStat (roID, status, time)>
```

**Example 示例**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>27</messageID>
   <roStat>
      <roID>5PM</roID>
      <status>MANUAL CTRL</status>
      <time>2009-04-11T14:22:07</time>
   </roStat>
</mos>
```

### 3.5.6 roReadyToAir - Identify a Running Order as Ready to Air 将运行顺序识别为就绪

**Purpose 目的**

The roReadyToAir message allows the NCS to signal the MOS that a Running Order has been editorially approved ready for air. 

roReadyToAir消息允许NCS向MOS发出信号，表明运行指令已经过编辑批准，可以开始运行。

**Response 响应**

roAck 

**Port 端口** 
MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述** 
```
mos
    mosID
    ncsID
    messageID
    roReadyToAir
       roID
       roAir 
```

**Syntax 语法**
```
<!ELEMENT roReadyToAir (roID, roAir)>
```
**Example 示例**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>30467</messageID>
   <roReadyToAir>
      <roID>5PM</roID>
      <roAir>READY</roAir>
   </roReadyToAir>
</mos>
```

## 3.6 ro Story and Item Sequence Modification 故事和道具序列修改

### 3.6.1 roStoryAppend - Append Stories to Running Order 在运行顺序中添加故事

**Purpose 目的**

The roStoryAppend message appends stories and all of their defined items at the end of a running order. 

roStoryAppend消息在运行顺序的末尾追加故事及其所有已定义的项。

**Note:**  The NCS should use the equivalent roElementAction message to achieve the same result.

**注意:** NCS应该使用等效的roElementAction消息来实现相同的结果。

**Response 响应**

roAck 

**Port 端口**

MOS Upper Port (10541) - Running Order

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roStoryAppend
       roID
       story+
         storyID
         storySlug?
         storyNum?
         mosExternalMetadata*
         item*
            itemID
            itemSlug?
            objID
            mosID
            mosAbstract?
 objPaths?
      objPath*
      objProxyPath*
            itemChannel?
            itemEdStart?
            itemEdDur?
            itemUserTimingDur?
            itemTrigger?
            macroIn?
            macroOut?
            mosExternalMetadata*
```
**Syntax 语法**
```
<!ELEMENT roStoryAppend (roID, story+)>
<!ELEMENT story (storyID, storySlug?, storyNum?, mosExternalMetadata*, item*)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
```
**Example 示例**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>12055</messageID>
   <roStoryAppend>
      <roID>5PM</roID>
      <story>
         <storyID>V: BRIDGE COLLAPSE</storyID>
         <storySlug>Bridge Collapse</storySlug>
         <storyNum>B7</storyNum>
         <item>
            <itemID>30848</itemID>
            <objID>M000627</objID>
            <mosID>testmos.enps.com</mosID>
            <objPaths>
               <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
               <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
            </objPaths>
            <itemEdStart>0</itemEdStart>
            <itemEdDur>815</itemEdDur>
            <itemUserTimingDur>310</itemUserTimingDur>
            <macroIn>c01/l04/dve07</macroIn>
            <macroOut>r00</macroOut>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSBXML2.08</mosSchema>
               <mosPayload>
                  <rate>52</rate>
                  <background>2</background>
                  <overlay>463</overlay>
               </mosPayload>
            </mosExternalMetadata>
         </item>
         <item>
            <itemID>30849</itemID>
            <objID>M000628</objID>
            <mosID>testmos</mosID>
            <itemEdStart>0</itemEdStart>
            <itemEdDur>815</itemEdDur>
            <itemUserTimingDur>310</itemUserTimingDur>
            <macroIn>c01/l04/dve07</macroIn>
            <macroOut>r00</macroOut>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
         </item>
      </story>
   </roStoryAppend>
</mos>
```

### 3.6.2 roStoryInsert - Insert Stories in Running Order 按运行顺序插入故事

**Purpose 目的**

This message inserts stories and all of their defined items before the referenced story in a Running Order.. 

该消息以运行顺序在引用的故事之前插入故事及其所有已定义的项。

Note: The NCS should use the equivalent ```<roElementAction>``` message to achieve the same result.

**Response 响应**

roAck

**Port 端口**

MOS Upper Port (10541) - Running Order

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roStoryInsert
       roID
       storyID
       story+
         storyID
         storySlug?
         storyNum?
         mosExternalMetadata*
         item*
            itemID
            itemSlug?
            objID
            mosID
            mosAbstract?
            objPaths?
               objPath*
               objProxyPath*
            itemChannel?
            itemEdStart?
            itemEdDur?
            itemUserTimingDur?
            itemTrigger?
            macroIn?
            macroOut?
            mosExternalMetadata* 
```
**Syntax 语法**
``` 
<!ELEMENT roStoryInsert (roID, storyID, story+)>
<!ELEMENT story (storyID, storySlug?, storyNum?, mosExternalMetadata*, item*)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
```
**Example 示例** 
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>2000340</messageID>
   <roStoryInsert>
      <roID>5PM</roID>
      <storyID>HOTEL FIRE</storyID>
      <story>
         <storyID>V: BRIDGE COLLAPSE</storyID>
         <storySlug>Bridge Collapse</storySlug>
         <storyNum>B7</storyNum>
         <item>
            <itemID>30848</itemID>
            <objID>M000627</objID>
            <mosID>testmos.enps.com</mosID>
            <objPaths>
               <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
               <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
            </objPaths>
            <itemEdStart>0</itemEdStart>
            <itemEdDur>815</itemEdDur>
            <itemUserTimingDur>310</itemUserTimingDur>
            <macroIn>c01/l04/dve07</macroIn>
            <macroOut>r00</macroOut>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSBXML2.08</mosSchema>
               <mosPayload>
                  <rate>52</rate>
                  <background>2</background>
                  <overlay>463</overlay>
               </mosPayload>
            </mosExternalMetadata>
         </item>
         <item>
            <itemID>30849</itemID>
            <objID>M000628</objID>
            <mosID>testmos</mosID>
            <itemEdStart>0</itemEdStart>
            <itemEdDur>815</itemEdDur>
            <itemUserTimingDur>310</itemUserTimingDur>
            <macroIn>c01/l04/dve07</macroIn>
            <macroOut>r00</macroOut>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
         </item>
      </story>
   </roStoryInsert>
</mos>
```

### 3.6.3 roStoryReplace - Replace a Story with Another in a Running Order 把一个故事按顺序替换成另一个故事

**Purpose 目的**

The roStoryReplace message replaces the referenced story with another story or stories. This messages also replaces all items associated with the original story or stories. 

roStoryReplace消息将引用的故事替换为另一个或多个故事。此消息还替换与原始故事相关联的所有项目。

**Note:**  The NCS should use the equivalent ```<roElementAction>``` message to achieve the same result.

**注意:** NCS应该使用等效的```<roElementAction>```消息来实现相同的结果。

**Response 响应** 

roAck 

**Port 端口** 

MOS Upper Port (10541) - Running Order

**Structural Outline 结构概述** 
```
mos
    mosID
    ncsID
    messageID
    roStoryReplace
       roID
       storyID
       story+
         storyID
         storySlug?
         storyNum?
         mosExternalMetadata*
         item*
            itemID
            itemSlug?
            objID
            mosID
            mosAbstract?
            objPaths?
               objPath*
               objProxyPath*
            itemChannel?
            itemEdStart?
            itemEdDur?
            itemUserTimingDur?
            itemTrigger?
            macroIn?    
            macroOut?
            mosExternalMetadata*
```
**Syntax 语法**
``` 
<!ELEMENT roStoryReplace (roID, storyID, story+)>
<!ELEMENT story (storyID, storySlug?, storyNum?, mosExternalMetadata*,  item*)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
```
**Example 示例**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>567</messageID>
   <roStoryReplace>
      <roID>5PM</roID>
      <storyID>P: PHILLIPS INTERVIEW</storyID>
      <story>
         <storyID>V: HOTEL FIRE</storyID>
         <storySlug>Hotel Fire</storySlug>
         <storyNum>C1</storyNum>
         <item>
            <itemID>30848</itemID>
            <itemSlug>Hotel Fire vo</itemSlug>
            <objID>M000702</objID>
            <mosID>testmos</mosID>
            <objPaths>
               <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
               <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
            </objPaths>
            <itemEdStart>0</itemEdStart>
            <itemEdDur>900</itemEdDur>
            <itemUserTimingDur>800</itemUserTimingDur>
            <macroIn>c01/l04/dve07</macroIn>
            <macroOut>r00</macroOut>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
         </item>
      </story>
      <story>
         <storyID>V: DORMITORY FIRE</storyID>
         <storySlug>Dormitory Fire</storySlug>
         <storyNum>C2</storyNum>
         <item>
            <itemID>1</itemID>
            <itemSlug>Dormitory Fire vo</itemSlug>
            <objID>M000705</objID>
            <mosID>testmos</mosID>
            <itemEdStart>0</itemEdStart>
            <itemEdDur>800</itemEdDur>
            <itemUserTimingDur>310</itemUserTimingDur>
            <macroIn>c01/l04/dve07</macroIn>
            <macroOut>r00</macroOut>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
         </item>
      </story>
   </roStoryReplace>
</mos>
```

### 3.6.4 roStoryMove – Move a story to a new position in the Playlist将一个故事移动到播放列表的新位置

**Purpose 目的**

This message allows a story to be moved to a new location in a playlist.  The first storyID is the ID of the story to be moved.  The second storyID is the ID of the story above which the first story is to be moved.

此消息允许将故事移动到播放列表中的新位置。第一个storyID是要移动的故事的ID。第二个storyID是要将第一个故事移到上面的故事的ID。
 
**Note:**  The NCS should use the equivalent ```<roElementAction>``` message to achieve the same result.

**注意:** NCS应该使用等效的```<roElementAction>```消息来实现相同的结果。
 
**Note**: If the second ```<storyID>``` tag is blank move the story to the bottom of the Running Order.

**注意**:如果第二个```<storyID>```标签是空的，将故事移动到运行顺序的底部。

**Response 响应**

roAck

**Port 端口**

MOS Upper Port (10541) - Running Order

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roStoryMove
       roID
       storyID
       storyID 
```
**Syntax 语法**
```
<!ELEMENT roStoryMove (roID, storyID, storyID)>
```

**Example 示例**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>40411</messageID>
   <roStoryMove>
      <roID>5PM</roID>
      <storyID>V: BRIDGE COLLAPSE</storyID>
      <storyID>P: PHILLIPS INTERVIEW</storyID>
   </roStoryMove>
</mos>
```
### 3.6.5 roStorySwap - Swap Positions of Stories in Running Order 按顺序交换故事的位置

**Purpose 目的**

The roStorySwap message swaps the positions of two stories and their associated Items in the Running Order. 

rostorswap消息按运行顺序交换两个报道及其相关项目的位置。

**Note:** The NCS should use the equivalent ```<roElementAction>``` message to achieve the same result.

**注意:** NCS应该使用等效的```<roElementAction>```消息来实现相同的结果。

**Response 响应**

roAck 

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roStorySwap
      roID
      storyID
      storyID
```

**Syntax 语法**
```
<!ELEMENT roStorySwap (roID, storyID, storyID)>
```

**Example 示例**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>509213</messageID>
   <roStorySwap>
      <roID>5PM</roID>
      <storyID>V: BRIDGE COLLAPSE</storyID>
      <storyID>P: PHILLIPS INTERVIEW</storyID>
   </roStorySwap>
</mos>
```

### 3.6.6 roStoryDelete - Delete Stories from Running Order 从运行序列中删除故事

**Purpose 目的**

The roStoryDelete message deletes the referenced Stories and all associated Items from the Running Order. 

roStoryDelete消息从运行订单中删除引用的故事和所有相关项目。

**Note:** The NCS should use the equivalent ```<roElementAction>``` message to achieve the same result.

**注意:** NCS应该使用等效的```<roElementAction>```消息来实现相同的结果。

**Response 响应**

roAck 

**Port 端口** 

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roStoryDelete
      roID
      storyID+ 
```

**Syntax 句法**
```
<!ELEMENT roStoryDelete (roID, storyID+)>
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>213405</messageID>
   <roStoryDelete>
   <roID>5PM</roID>
      <storyID>V: BRIDGE COLLAPSE</storyID>
      <storyID>P: PHILLIPS INTERVIEW</storyID>
   </roStoryDelete>
</mos>
```

### 3.6.7 roStoryMoveMultiple – Move one or more stories to a new position in the playlist将一个或多个故事移动到播放列表中的新位置

**Purpose 目的**

This command allows one or more stories to be moved to a new location in the playlist. The last storyID is the ID of the story before which to insert the new stories. All remaining storyIDs identify stories to insert at that location. The resulting playlist has all the moved stories appearing in the order specified in the command before the reference story. If the last storyID is blank, the stories are moved to the end of the playlist.

此命令允许将一个或多个故事移动到播放列表中的新位置。最后一个storyID是要在其之前插入新故事的故事ID。所有剩余的storyid标识要插入到该位置的故事。生成的播放列表中，所有移动的故事都按照命令中指定的顺序出现在参考故事之前。如果最后一个storyID为空，则将故事移到播放列表的末尾。
 
Note:  The NCS should use the equivalent ```<roElementAction>``` message to achieve the same result.

注意:NCS应该使用等效的```<roElementAction>```消息来实现相同的结果。

**Validation 验证**

Duplicate storyIDs are not permitted with in the storyID list.  This prevents the move from being ambiguous; if two IDs are the same, it is unclear where in the playlist the story with duplicate ID must be placed.  

storyID列表中不允许出现重复的storyID。这避免了移动的模糊性;如果两个ID相同，不清楚重复ID的故事应该放在播放列表的哪个位置。

**Response 响应**

roAck

**Port 端口**

MOS Upper Port (10541) – Running Order

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roStoryMoveMultiple
      roID
      storyID+
```

**Syntax 语法**
```
<!ELEMENT roStoryMoveMultiple (roID, storyID+ )>
```
**Example 示例**
If the 5PM running order has stories in the order 1 2 3 4 5 6, the following command will change the story order to 2 3 5 6 1 4.

如果5PM运行顺序中有顺序为1 2 3 4 5 6的报道，下面的命令将把报道顺序更改为2 3 5 6 1 4。
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>789437</messageID>
   <roStoryMoveMultiple>
      <roID>5PM</roID>
      <storyID>2</storyID>
      <storyID>3</storyID>
      <storyID>5</storyID>
      <storyID>6</storyID>
      <storyID>1</storyID>
   </roStoryMoveMultiple>
</mos>
```

### 3.6.8 roItemInsert – Insert Items in Story 在故事中插入元素

**Purpose 目的**

This message allows one or more items to be inserted before a referenced item in a story in the playlist. The first itemID is the ID of the item before which to insert the new items. If the first itemID is blank, the items are inserted at the end of the story.

此消息允许在播放列表中的故事中引用的项目之前插入一个或多个项目。第一个itemID是要在其前面插入新项的项的ID。如果第一个itemID为空，则在故事的末尾插入项目。

Note:  The NCS should use the equivalent ```<roElementAction>``` message to achieve the same result.

注意:NCS应该使用等效的```<roElementAction>```消息来实现相同的结果。

**Validation 验证**

Duplicate itemIDs are not permitted.  The protocol requires that itemIDs must be unique within a story.  

不允许重复的项目id。协议要求itemid在一个报道中必须是唯一的。

**Response 响应**

roAck
 
**Port 端口**

MOS Upper Port (10541) – Running Order
 
**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roItemInsert
      roID
      storyID
      itemID
      item+
         itemID
         itemSlug?
         objID
         mosID
         mosAbstract?
         objPaths?
      item+
         itemID
         itemSlug?
         objID
         mosID
         mosAbstract?
         itemChannel?
         itemEdStart?
         itemEdDur?
         itemUserTimingDur?
         itemTrigger?
         macroIn?
         macroOut?
         mosExternalMetadata* 
```

**Syntax 句法**
```
<!ELEMENT roItemInsert (roID, storyID, itemID, item+)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
```

**Example 示例**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>5099</messageID>
   <roItemInsert>
      <roID>5PM</roID>
      <storyID>2597609</storyID>
      <itemID>5</itemID>
      <item>
         <itemID>30848</itemID>
         <itemSlug>Hotel Fire vo</itemSlug>
         <objID>M00702</objID>
         <mosID>testmos</mosID>
         <objPaths>
            <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
            <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
         </objPaths>
         <itemEdStart>0</itemEdStart>
         <itemEdDur>900</itemEdDur>
         <itemUserTimingDur>310</itemUserTimingDur>
      </item>
      <item>
         <itemID>1</itemID>
         <itemSlug>Dormitory Fire vo</itemSlug>
         <objID>M00705</objID>
         <mosID>testmos</mosID>
         <itemEdStart>0</itemEdStart>
         <itemEdDur>800</itemEdDur>
         <itemUserTimingDur>310</itemUserTimingDur>
      </item>
   </roItemInsert>
</mos>
```

### 3.6.9 roItemReplace – Replace an Item with one or more Items in a Story 用故事中的一个或多个元素替换一个元素

**Purpose 目的**

The roItemReplace message replaces the referenced item in a story with one or more items.

消息roItemReplace用一个或多个元素替换故事中引用的元素。

Note:  The NCS should use the equivalent ```<roElementAction>``` message to achieve the same result.

**Validation 验证**

Duplicates are not permitted in the list of items.  The protocol requires that itemIDs are unique within a story.  The referenced item, specified by the first itemID, may appear only once in the list of items.

项目清单中不允许有重复项。协议要求itemid在一个故事中是唯一的。由第一个itemID指定的引用项只能在项列表中出现一次。

**Response 响应**

roAck

**Port 端口**

MOS Upper Port (10541) – Running Order
 
**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roItemReplace
      roID
      storyID
      itemID
      item+
         itemID
         itemSlug?
         objID
         mosID
         mosAbstract?
         objPaths?
            objPath*
            objProxyPath*
         itemChannel?
         itemEdStart?
         itemEdDur?
         itemUserTimingDur?
         itemTrigger?
         macroIn?
         macroOut?
         mosExternalMetadata*
```

**Syntax 句法**
```
<!ELEMENT roItemReplace (roID, storyID, itemID, item+)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
```
 
**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>6528</messageID>
   <roItemReplace>
      <roID>5PM</roID>
      <storyID>2597609</storyID>
      <itemID>5</itemID>
      <item>
         <itemID>30848</itemID>
         <itemSlug>Hotel Fire vo</itemSlug>
         <objID>M00702</objID>
         <mosID>testmos</mosID>
         <objPaths>
            <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
            <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
         </objPaths>
         <itemEdStart>0</itemEdStart>
         <itemEdDur>900</itemEdDur>
         <itemUserTimingDur>810</itemUserTimingDur>
      </item>
      <item>
         <itemID>1</itemID>
         <itemSlug>Dormitory Fire vo</itemSlug>
         <objID>M00705</objID>
         <mosID>testmos</mosID>
         <itemEdStart>0</itemEdStart>
         <itemEdDur>800</itemEdDur>
         <itemUserTimingDur>610</itemUserTimingDur>
      </item>
   </roItemReplace>
</mos>
```

### 3.6.10 roItemMoveMultiple – Move one or more Items to a specified position within a Story将一个或多个项目移动到报道中的指定位置

**Purpose 目的**

The roItemMoveMultiple message allows one or more items in a story to be moved to a new location in the story . The last itemID is the ID of the item before which to insert the new items. All remaining itemIDs identify items to insert at that location. The resulting story has all the moved items appearing before the reference item in the order specified in the command. If the last itemID is blank, the items are moved to the end of the story.

roItemMoveMultiple消息允许将故事中的一个或多个项目移动到故事中的新位置。最后一个itemID是要在其前面插入新项的项的ID。其余的itemid标识要在该位置插入的项目。生成的故事中，所有移动的项都按照命令中指定的顺序出现在引用项之前。如果最后一个itemID为空，则将项目移动到故事的末尾。

Note:  The NCS should use the equivalent roElementAction message to achieve the same result.

注意:NCS应该使用等效的roElementAction消息来实现相同的结果。

**Validation**

There may be no duplicates in the list of itemIDs.  This prevents the move from being ambiguous; if two itemIDs are the same, it is unclear where in the story the item with that ID must be placed.  

itemid列表中不能有重复项。这避免了移动的模糊性;如果两个物品的ID相同，那么这个ID对应的物品应该放在故事中的哪个位置就不清楚了。

**Response 响应**

roAck

**Port 端口**

MOS Upper Port (10541) – Running Order

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roItemMoveMultiple
      roID
      storyID
      itemID+
```
 
**Syntax 句法**
```
<!ELEMENT roItemMoveMultiple (roID, storyID, itemID+ )>
```

**Example 例子**
In the 5PM running order, if the ‘Barn Fire’ story has items in the order 1 2 3 4 5 6, the following command will change the item order to 2 3 5 6 1 4.

在下午5点的运行顺序中，如果' Barn Fire '故事的物品顺序为1 2 3 4 5 6，那么下面的命令将更改物品顺序为2 3 5 6 1 4。

```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>3011</messageID>
   <roItemMoveMultiple>
      <roID>5PM</roID>
      <storyID>Barn Fire</storyID>
      <itemID>2</itemID>
      <itemID>3</itemID>
      <itemID>5</itemID>
      <itemID>6</itemID>
      <itemID>1</itemID>
   </roItemMoveMultiple>
</mos>
```

### 3.6.11 roItemDelete – Delete Items in Story 删除故事中的元素

**Purpose 目的**

The roItemDelete message deletes one or more items in a story.

消息roItemDelete删除故事中的一个或多个条目。
 
Note:  The NCS should use the equivalent roElementAction message to achieve the same result.

注意:NCS应该使用等效的roElementAction消息来实现相同的结果。

**Response 响应**

roAck
 
**Port 端口**

MOS Upper Port (10541) – Running Order
 
**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roItemDelete
      roID
      storyID
      itemID+
```
**Syntax 句法**
```
<!ELEMENT roItemDelete (roID, storyID, itemID+ )>
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>4000512</messageID>
   <roItemDelete>
      <roID>5PM</roID>
      <storyID>2</storyID>
      <itemID>4</itemID>
      <itemID>7</itemID>
      <itemID>10</itemID>
      <itemID>6</itemID>
   </roItemDelete>
</mos>
```

### 3.6.12 roElementAction – Performs specific Action on a Running Order 按运行顺序执行特定的操作

**Purpose 目的**

The roElementAction command executes INSERT, REPLACE, MOVE, DELETE, and SWAP operations on one or more elements in a playlist.  The elements can be either Stories or Items. The command specifies one or more source elements and a single target element. The source elements are those Stories or Items to be acted upon. The target element specifies where in the running order the actions take place.  

roElementAction命令对播放列表中的一个或多个元素执行INSERT、REPLACE、MOVE、DELETE和SWAP操作。元素可以是故事，也可以是项目。该命令指定一个或多个源元素和一个目标元素。源元素是要执行的故事或项目。目标元素指定操作在运行顺序中发生的位置。

As with the story-level and item-level commands, the INSERT and REPLACE operations send new content to the MOS. Thus the element_source tag must contain either all Stories or all Items, depending on which is being inserted or replaced.

与故事级和物品级命令一样，插入和替换操作会向MOS发送新的内容。因此，element_source标记必须包含所有报道或所有项目，这取决于插入或替换的是哪个。

The MOVE, DELETE, and SWAP operations act on content already existing in the MOS. Thus the element_source tag must contain either all storyIDs or all itemIDs, depending on which is being moved, deleted, or swapped.

移动、删除和交换操作作用于已经存在于MOS中的内容。因此，element_source标签必须包含所有的storyid或所有的itemid，这取决于哪个被移动、删除或交换。

The following table describes what goes in the element_source and the element_target for each of the eight possible operations.

下表描述了八种可能操作的element_source和element_target中的内容。

Operation	In element_target	In element_source
Inserting stories	A storyID specifying the story before which the source stories are inserted	One or more stories to insert 

插入故事一个故事id，指定源故事在其之前插入的故事，一个或多个要插入的故事

Inserting items	A storyID and itemID specifying the item before which the source items are inserted	One or more items to insert

一个storyID和一个itemID，指定在源元素之前插入一个或多个元素

Replacing a story	A storyID specifying the story to be replaced	One or more stories to put in its place

替换一个报道一个指定要替换的报道的storyID一个或多个报道放在它的位置上

Replacing an item	A storyID and itemID specifying the item to be replaced	One or more items to put in its place

用一个storyID和一个itemID来指定要替换的元素

Moving stories	A storyID specifying the story before which the source stories are moved	One or more storyIDs specifying the stories to be moved

一个故事id，指定源故事在此之前被移动的故事。一个或多个故事id，指定要移动的故事

Moving items	A storyID and itemID specifying the item before which the source items are moved	One or more itemIDs specifying the items in the story to be moved

一个storyID和一个itemID，指定源项目在此之前被移动;一个或多个itemID，指定故事中的项目被移动

Deleting stories	Not needed, since deletes don’t happen relative to another story	One or more storyIDs specifying the stories to be deleted

删除不需要的故事，因为删除不会相对于另一个故事发生一个或多个指定要删除的故事id

Deleting items	A storyID specifying the story containing the items to be deleted	One or more itemIDs specifying the items in the story to be deleted

一个指定包含要删除的项目的故事id;一个或多个指定要删除的项目的故事id

Swapping stories	An empty storyID tag, or the element_target tag itself is absent	Exactly two storyIDs specifying the stories to be swapped

交换报道一个空的storyID标签，或者element_target标签本身正好缺少两个指定要交换的报道的storyID

Swapping items	A storyID specifying the story containing the items to be swapped	Exactly two itemIDs specifying the items to be swapped

交换元素一个指定包含要交换的元素的storyID正好两个指定要交换的元素的itemid

Note:  This message effectively replaces messages 3.6.1 – 3.6.11 and will be supported in future versions of MOS.

注意:此消息有效地替换了3.6.1 - 3.6.11消息，并将在MOS的未来版本中得到支持。

**Response 响应**

roAck 

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roElementAction (operation = (INSERT, REPLACE, MOVE, DELETE,SWAP))
      roID
      element_target?
         storyID
         itemID?
      element_source
         story+ or item+ or storyID+ or itemID+
```

**Syntax 句法**
```
<!ELEMENT roElementAction (roID, element_target?, element_source)>
<!ELEMENT element_target  (storyID, itemID?)>
<!ELEMENT element_source  (story+ | item+ | storyID+ | itemID+)>
<!ATTLIST roElementAction operation CDATA #REQUIRED>
```

Because this command is complex, we provide several examples.

因为这个命令很复杂，我们提供几个例子。

**Insert example 1 - inserting a story in a rundown: 在纲要中插入一个故事**

Insert a new story with storyID=17 before the story with storyID = 2 in the 5PM running order.

在下午5点的运行顺序中，在storyID= 2的故事之前插入一个storyID=17的新故事。
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>4433250443</messageID>
   <roElementAction operation="INSERT">
      <roID>5PM</roID>
      <element_target>
         <storyID>2</storyID>
      </element_target>
      <element_source>
         <story>
            <storyID>17</storyID>
            <storySlug>Barcelona Football</storySlug>
            <storyNum>A2</storyNum>
            <item>
               <itemID>27</itemID>
               <objID>M73627</objID>
               <mosID>testmos</mosID>
               <objPaths>
                  <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
                  <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
                  <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.wmv</objMetadataPath>
               </objPaths>
               <itemEdStart>0</itemEdStart>
               <itemEdDur>715</itemEdDur>
               <itemUserTimingDur>415</itemUserTimingDur>
            </item>
            <item>
               <itemID>28</itemID>
               <objID>M73628</objID>
               <mosID>testmos</mosID>
               <itemEdStart>0</itemEdStart>
               <itemEdDur>315</itemEdDur>
            </item>
         </story>
      </element_source>
   </roElementAction>
</mos>
```

**Insert example 2 - inserting a new item into a story: 向故事中插入新元素**

Insert a new item with storyID =27 before the item with storyID = 23 within the story with storyID =2.

在storyID =2的文章中，在storyID = 23的文章之前插入一个storyID =27的新文章。

```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>44333</messageID>
   <roElementAction operation="INSERT">
      <roID>5PM</roID>
      <element_target>
         <storyID>2</storyID>
         <itemID>23</itemID>
      </element_target>
      <element_source>
         <item>
            <itemID>27</itemID>
            <itemSlug>NHL PKG</itemSlug>
            <objID>M19873</objID>
            <mosID>testmos</mosID>
            <objPaths>
               <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
               <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
               <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.wmv</objMetadataPath>
            </objPaths>
            <itemEdStart>0</itemEdStart>
            <itemEdDur>700</itemEdDur>
            <itemUserTimingDur>690</itemUserTimingDur>
         </item>
      </element_source>
   </roElementAction>
</mos>
```

**Replace example 1 - replacing a story in a rundown: 在纲要中替换一个故事**

Replace the story with storyID = 2 (in the 5PM running order) with a new story with storyID = 17.

用storyID = 17的新故事替换storyID = 2的故事(在下午5点的运行顺序中)。

```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>44334</messageID>
   <roElementAction operation="REPLACE">
      <roID>5PM</roID>
      <element_target>
         <storyID>2</storyID>
      </element_target>
      <element_source>
         <story>
            <storyID>17</storyID>
            <storySlug>Porto Football</storySlug>
            <storyNum>A2</storyNum>
            <item>
               <itemID>27</itemID>
               <objID>M73627</objID>
               <mosID>testmos</mosID>
               <objPaths>
                  <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
                  <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
                  <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.wmv</objMetadataPath>
               </objPaths>
               <itemEdStart>0</itemEdStart>
               <itemEdDur>715</itemEdDur>
               <itemUserTimingDur>415</itemUserTimingDur>
            </item>
            <item>
               <itemID>28</itemID>
               <objID>M73628</objID>
               <mosID>testmos</mosID>
               <itemEdStart>0</itemEdStart>
               <itemEdDur>315</itemEdDur>
            </item>
         </story>
      </element_source>
   </roElementAction>
</mos>
```

**Replace example 2 - replacing an item in a story: 替换故事中的一个条目**

Replace the item with storyID = 23 with new item with storyID = 27 within the story with storyID = 2.

在story id = 2的故事中，将storyID = 23的条目替换为storyID = 27的新条目。

```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>44335</messageID>
   <roElementAction operation="REPLACE">
      <roID>5PM</roID>
      <element_target>
         <storyID>2</storyID>
         <itemID>23</itemID>
      </element_target>
      <element_source>
         <item>
            <itemID>27</itemID>
            <itemSlug>NHL PKG</itemSlug>
            <objID>M19873</objID>
            <mosID>testmos</mosID>
            <objPaths>
               <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
               <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
               <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.wmv</objMetadataPath>
            </objPaths>
            <itemEdStart>0</itemEdStart>
            <itemEdDur>700</itemEdDur>
            <itemUserTimingDur>690</itemUserTimingDur>
         </item>
      </element_source>
   </roElementAction>
</mos>
```

**Move example 1 - moving a story: 移动故事：**

This moves the story with storyID =7 before the story with storyID =2 in the 5PM running order.

这样，在下午5点的运行顺序中，storyID =7的故事会排在storyID =2的故事之前。

```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>44336</messageID>
   <roElementAction operation="MOVE">
      <roID>5PM</roID>
      <element_target>
         <storyID>2</storyID>
      </element_target>
      <element_source>
         <storyID>7</storyID>
      </element_source>
   </roElementAction>
</mos>
```

**Move example 2 - moving a block of stories: 移动一组故事**

This moves stories with storyID = 7 and storyID = 12 before story with storyID = 2 in the 5PM running order.

在下午5点的运行顺序中，故事id = 7和故事id = 12的故事会排在故事id = 2的故事之前。

```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>44337</messageID>
   <roElementAction operation="MOVE">
      <roID>5PM</roID>
      <element_target>
         <storyID>2</storyID>
      </element_target>
      <element_source>
         <storyID>7</storyID>
         <storyID>12</storyID>
      </element_source>
   </roElementAction>
</mos>
```

**Move example 3 - moving items within a story: 在故事中移动项目**

This moves an item with storyID = 23 and storyID = 24 before the item with storyID = 12 within the story with storyID = 2 in the 5PM running order.

在下午5点的运行顺序中，storyID = 2的故事中，storyID = 23和storyID = 24的元素会被移动到storyID = 12之前。

```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>44338</messageID>
   <roElementAction operation="MOVE">
      <roID>5PM</roID>
      <element_target>
         <storyID>2</storyID>
         <itemID>12</itemID>
      </element_target>
      <element_source>
         <itemID>23</itemID>
         <itemID>24</itemID>
      </element_source>
   </roElementAction>
</mos>
```

**Delete example 1 - deleting a story from the rundown: 在概要中删除一个故事**

This removes the story with storyID = 3 from the 5PM running order.

这将从下午5点的运行顺序中删除storyID = 3的故事。
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>44339</messageID>
   <roElementAction operation="DELETE">
      <roID>5PM</roID>
      <element_source>
         <storyID>3</storyID>
      </element_source>
   </roElementAction>
</mos>
```

**Delete example 2 - deleting items from a story: 从故事中删除项目**

This removes items with storyID = 23 and storyID = 24 from the story with storyID = 2.

这将从故事id = 2的故事中删除故事id = 23和故事id = 24的元素。

```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>44340</messageID>
   <roElementAction operation="DELETE">
      <roID>5PM</roID>
      <element_target>
         <storyID>2</storyID>
      </element_target>
      <element_source>
         <itemID>23</itemID>
         <itemID>24</itemID>
      </element_source>
   </roElementAction>
</mos>
```

**Swap example 1 – swapping two stories in the rundown: 交换两个故事**

交换示例1-在纲要中交换两个故事

This swaps the story with storyID = 3 with the story with storyID = 5 in the 5PM running order.

```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>44339</messageID>
   <roElementAction operation="SWAP">
      <roID>5PM</roID>
      <element_source>
         <storyID>3</storyID>
         <storyID>5</storyID>
      </element_source>
   </roElementAction>
</mos>
```

**Swap example 2 – swapping two items in a story: 交换故事中的两个项目**

This swaps the items with storyID = 23 and the item with storyID = 24 in the story with storyID = 2.

这会将故事id = 23的条目和故事id = 24的条目进行交换。

``` 
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>44340</messageID>
   <roElementAction operation="SWAP">
      <roID>5PM</roID>
      <element_target>
         <storyID>2</storyID>
      </element_target>
      <element_source>
         <itemID>23</itemID>
         <itemID>24</itemID>
      </element_source>
   </roElementAction>
</mos>
```

## 3.7. ro Control and Status feedback 控制和状态反馈

### 3.7.1 roItemStat - Status of a Single Item in a MOS Running Order MOS运行顺序中单个项目的状态

**Purpose 目的**

The roItemStat message provides a method for the MOS to update the NCS on the status of an individual Item in a Running Order. This allows the NCS to reflect the status of individual Items in the MOS Running Order in the NCS Running Order display. 

roItemStat消息为MOS提供了一种方法，用于更新NCS运行顺序中单个项目的状态。这允许NCS在NCS运行顺序显示中反映MOS运行顺序中各个项目的状态。

**Response 响应**

roAck 

**Port 端口**
MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roItemStat
       roID
       storyID
       itemID
       objID
       itemChannel?
       status
       time
```

**Syntax 句法**
```
<!ELEMENT roItemStat (roID, storyID, itemID, objID, itemChannel?, status, time)>
```
**Example 示例**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>506702</messageID>
   <roItemStat>
      <roID>5PM</roID>
      <storyID>HOTEL FIRE</storyID>
      <itemID>0</itemID>
      <objID>A0295</objID>
      <itemChannel>B</itemChannel>
      <status>PLAY</status>
      <time>2009-04-11T14:13:53</time>
   </roItemStat>
</mos>
```

### 3.7.2 roElementStat - Status of a Single Element in a MOS Running Order MOS运行顺序中单个元素的状态

**Purpose 目的**

roElementStat is a method for the MOS to update the NCS on the status of any ITEM, STORY, or RO.  This allows the NCS to reflect the status of any element in the MOS Running Order in the NCS Running Order display.  

roElementStat是MOS用于更新任何ITEM、STORY或RO状态的NCS的方法。这允许NCS在NCS运行顺序显示中反映MOS运行顺序中任何元素的状态。

This message is a member of both profile 2 and 4.  For use with profile 2 set the element attribute to either ITEM or RO to update the NCS on the status of an ITEM or a RO.  

此消息是配置文件2和配置文件4的成员。在配置文件2中，将元素属性设置为ITEM或RO，以更新一个ITEM或RO的状态。

Note: roElementStat makes roStat and roItemStat legacy commands. 

注意:roElementStat使roStat和roItemStat遗留命令。

**Response 响应**

roAck 

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roElementStat (element = {RO,STORY,ITEM) 
       roID
       storyID?
       itemID?
       objID?
       itemChannel?
       status
       time
```
**Syntax 句法**
```
<!ELEMENT roElementStat (roID, storyID?, itemID?, objID?, itemChannel?, status, time)>
<!ATTLIST roElementStatus  element CDATA  #REQUIRED>
```
**Example Item Status**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>506702</messageID>
   <roElementStat element = “ITEM”>
      <roID>5PM</roID>
      <storyID>HOTEL FIRE </storyID>
      <itemID>0</itemID>
      <objID>A0295</objID>
      <itemChannel>B</itemChannel>
      <status>PLAY</status>
      <time>2009-04-11T14:13:53</time>
   </roElementStat>
</mos>
```
**Example Story Status**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>506702</messageID>
   <roElementStat element="STORY">
      <roID>5PM</roID>
      <storyID>HOTEL FIRE </storyID>
      <status>PLAY</status>
      <time>2009-04-11T14:13:53</time>
   </roElementStat>
</mos> 
```

**Example RO Status**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>506702</messageID>
   <roElementStat element = “RO”> 
      <roID>5PM</roID>
      <status>MANUAL CTRL</status>
      <time>2009-04-11T14:13:53</time>
   </roElementStat> 
</mos>
```

### 3.7.3 roItemCue – Notification of Item Event 项目事件通知

**Purpose 目的**

The roItemCue message allows a device, such as a prompter, to send a time cue for an Item. 

roItemCue消息允许一个设备(如提示器)发送一个项目的时间提示。

**Description 说明**

This command allows a non MOS or NCS device to send a time cue to the parent Media Object Server (or Automation MOS) for a specific Item event.  This is not a command to execute or play.  Instead, this is intended to provide feedback to the parent device as to the current execution point of the program. 

此命令允许非MOS或NCS设备为特定项目事件向父媒体对象服务器(或自动化MOS)发送时间提示。这不是要执行或播放的命令。相反，它旨在向父设备提供有关程序当前执行点的反馈。

The values ```<mosID>```, ```<roID>```, ```<storyID>```, and ```<itemID>``` are derived from the Item reference embedded in a story.  The story information is assumed to be transmitted via the roStorySend message. 
The Media Object Server or automation device that receives this command may use this information to update status or generate device triggers.  Optionally, the message may be redirected to the NCS as a means of providing additional status information. 

值```<mosID>```、```<roID>```、```<storyID>```和```<itemID>```来自嵌入在故事中的Item引用。假定故事信息是通过roStorySend消息传输的。
接收此命令的媒体对象服务器或自动化设备可以使用此信息更新状态或生成设备触发器。可选地，可以将消息重定向到NCS，作为提供附加状态信息的一种手段。

**Response 响应**

roAck

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos     
   mosID          
   ncsID
   messageID  
   roItemCue   
      mosID       
      roID           
      storyID      
      itemID       
      roEventType
      roEventTime
      mosExternalMetadata*
```

**Syntax 句法**
```
<!ELEMENT roItemCue (mosID, roID, storyID, itemID, roEventType, roEventTime, mosExternalMetadata*)>
<!ELEMENT roEventType (#PCDATA)>
<!ELEMENT roEventTime (#PCDATA)>
```

**Example 例子**
An example of a notification message forced to the NCS: 

强制发送给NCS的通知消息示例:

```
<mos>
   <mosID>prompt.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>400932</messageID>
   <roItemCue>
      <mosID>videoserver.station.group.com</mosID>
      <roID>96857485</roID>
      <storyID>5983A501:0049B924:8390EF2B</storyID>
      <itemID>234343234</itemID>
      <roEventType>Prompter</roEventType>
      <roEventTime>2000-03-20T10:45:00.00</roEventTime>
      <mosExternalMetadata>
         <mosScope>PLAYLIST</mosScope>
         <mosSchema>http://ncsA4.com/mos/supported_schemas/NCSBBBBXML2.08</mosSchema>
         <mosPayload>
            <triggeredby>operator</triggeredby>
            <operatorType>prompter</operatorType>
            <netPropDelay>10</netPropDelay>
         </mosPayload>
      </mosExternalMetadata>
   </roItemCue>
</mos>
```

An example of a notification message sent to the parent MOS.  Note the counterintuitive assignment of the parent MOS name to the ```<ncsID>``` field:

发送给父MOS的通知消息示例。注意父节点MOS名称的```<ncsID>```字段的赋值是违反直觉的:

```
<mos>
   <mosID>prompt.station.com</mosID>
   <ncsID>videoserver.station.group.com</ncsID>
   <messageID>400932</messageID>
   <roItemCue>
      <mosID>videoserver.station.group.com</mosID>
      <roID>96857485</roID>
      <storyID>5983A501:0049B924:8390EF2B</storyID>
      <itemID>234343234</itemID>
      <roEventType>Prompter</roEventType>
      <roEventTime>2000-03-20T10:45:00.00</roEventTime>
      <mosExternalMetadata>
         <mosScope>PLAYLIST</mosScope>
         <mosSchema>http://ncsA4.com/mos/supported_schemas/NCSBBBBXML2.08</mosSchema>
         <mosPayload>
            <triggeredby>operator</triggeredby>
            <operatorType>prompter</operatorType>
            <netPropDelay>10</netPropDelay>
         </mosPayload>
      </mosExternalMetadata>
   </roItemCue>
</mos>
```

### 3.7.4 roCtrl – Running Order Control 

**Purpose 目的**

The roCtrl message allows basic control of a media object server via simple commands such as READY, EXECUTE, PAUSE, STOP and SIGNAL

roCtrl消息允许通过简单的命令(如READY, EXECUTE, PAUSE, STOP和SIGNAL)对媒体对象服务器进行基本控制

**Description 描述**

The roCtrl message allows control of a running order at three levels: the Running Order itself, a Story, and an Item.  The commands READY, EXECUTE, PAUSE and STOP, as well as the general indicator, SIGNAL, can be addressed at each level.  In other words, a single command can begin EXECUTION of an entire Running Order, of a Story containing multiple Items, or of a single Item. 

roCtrl消息允许在三个层次上控制运行顺序:运行顺序本身、故事和项目。命令READY, EXECUTE, PAUSE和STOP，以及通用指示器SIGNAL，可以在每个级别处理。换句话说，单个命令可以开始执行整个运行订单、包含多个项目的故事或单个项目。

The NCS indicates the level at which to execute a command by leaving the lower level IDs empty:

NCS表示执行命令的级别，较低级别的id为空:
- if only storyID  and itemID  are empty, the command is executed on the specified Running Order.

如果只有storyID和itemID为空，则按指定的运行顺序执行命令。

- If only itemID  is empty, the command is executed on the specified Story.

如果只有“itemID”为空，则对指定的新闻执行该命令。

- If none of the three IDs are empty, the command is executed on the specified Item.

如果三个id都不为空，表示对指定项执行命令。

**Response 响应**

roAck

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos     
   mosID          
   ncsID
   messageID   
   roCtrl            
      roID           
      storyID      
      itemID       
      command
      mosExternalMetadata*
```

**Syntax 句法**
```
<!ELEMENT roCtrl (roID, storyID, itemID, command, mosExternalMetadata*)>
<!ELEMENT command (READY|EXECUTE|PAUSE|STOP|SIGNAL)>
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>3007</messageID>
   <roCtrl>
      <roID>3dedde9jd</roID>
      <storyID>A3fds3d</storyID>
      <itemID>30848</itemID>
      <command>EXECUTE</command>
   </roCtrl>
</mos>
```

## 3.8 Metadata Export 元数据导出

### 3.8.1 roStorySend – Send Story information, including Body of the Story 发送故事信息，包括故事的主体

**Purpose 目的**

This message enables sending the body of story from the NCS to a Media Object Server. Item references ```<storyItem>```are embedded within the story’s text.  These item references are not intended to be displayed on the prompter, but instead can optionally be used to send a message ```<roItemCue>``` to the media object server indicated in the embedded reference.  Composed from information in the embedded item reference, the ```<roItemCue>```  message could be generated by the prompter as this hidden text ```<storyItem>``` scrolls past the imaginary execution/read line of the prompter display.  

此消息允许将故事正文从NCS发送到媒体对象服务器。项目引用```<storyItem>```嵌入到故事的文本中。这些项目引用不打算显示在提示器上，而是可选地用于向嵌入引用中指出的媒体对象服务器发送消息```<roItemCue>```。由嵌入项引用中的信息组成，当这个隐藏文本```<storyItem>```滚动过提示器显示的假想执行/读取行时，提示器可以生成```<roItemCue>```消息。

The ```<storyItem>``` information can also optionally allow the prompter vendor to display the length of the embedded object and perhaps even a countdown.

```<storyItem>```信息还可以允许提示器供应商显示嵌入对象的长度，甚至可能是倒计时。

The ```<roStorySend>``` message is able to transmit agency/wire protocol data by adding the optional attribute Read1stMEMasBody to the ```<storyBody>``` tag and settting it to true.  The Read1stMEMasBody tag will allow the first MEM block to substitute the story body.  Users should look for the body of the story in the first MEM block.  Examples of agency/wire data are newsML, IPC, NAA, and other custom formats.   Read1stMEMasBody is boolean the proper syntax would be: Read1stMEMasBody=”true” or Read1stMEMasBody=”false.”

```<roStorySend>```消息能够通过向```<storyBody>```标记添加可选属性Read1stMEMasBody并将其设置为true来传输代理/有线协议数据。Read1stMEMasBody标记将允许第一个MEM块替换故事体。用户应该在第一个MEM块中寻找故事主体。机构/有线数据的例子有newsML、IPC、NAA和其他自定义格式。Read1stMEMasBody是布尔值，正确的语法应该是:Read1stMEMasBody= " true "或Read1stMEMasBody= " false "。

Prompters, radio systems, external archive systems, accounting systems, and potentially other systems and devices can make use of this  information.

提示器、无线电系统、外部存档系统、会计系统以及其他可能的系统和设备都可以利用这些信息。

**Response 响应**

roAck

**Port 端口**

MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID  
   roStorySend
      roID
      storyID
      storySlug?
      storyNum?
      storyBody (Read1stMEMasBody)                     
         storyPresenter*
         storyPresenterRR*
                      p*
                         em*
                         tab*
                         pi*
                         pkg*
                         b*
                         I*
                         u*
                         storyItem*
                            itemID
                            itemSlug?
                            objID
                            mosID
                            mosAbstract?
 	       objPaths?
  		objPath*
 		objProxyPath*
                      objMetadataPath
                            itemChannel?
                            itemEdStart?
                            itemEdDur?            
                            itemUserTimingDur?
                            itemTrigger?
                            macroIn?
                            macroOut?
                                       mosExternalMetadata*
           mosExternalMetadata*
```

**Syntax 语法**
```
<!ELEMENT roStorySend (roID, storyID, storySlug?, storyNum?, storyBody, mosExternalMetadata*)>
<!ATTLIST storyBody
		Read1stMEMasBody CDATA #IMPLIED
> 

<!ELEMENT storyBody ((storyPresenter*, storyPresenterRR*, p*, storyItem*)*)>
<!ELEMENT storyPresenter (#PCDATA)>
<!ELEMENT storyPresenterRR (#PCDATA)>
<!ELEMENT storyItem (itemID, itemSlug?, objID, mosID, mosAbstract?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)> 
<!ELEMENT p (#PCDATA | em | tab | pi | pkg | b | i | u)*>  
<!ELEMENT pi (#PCDATA |  b | i | u)*>  
<!ELEMENT pkg (#PCDATA |  b | i | u)*>  
<!ELEMENT b (#PCDATA |  i | u)*>  
<!ELEMENT i (#PCDATA |  b | u)*>  
<!ELEMENT u (#PCDATA |  b | i)*>
```

**Example - roStorySend**

The roStorySend and roCreate messages are used in conjuction for prompter implementations.  The roCreate message sends all the stories in a Running Order to the prompter (Forced Playlist Construction), this includes all stories, not just stories which contain the prompter’s MOS ID. This workflow establishes a list of all story ID’s and pointers in the order they will air for the associated running order.  The prompter uses this information to sequence the story information sent in the ```<roStorySend>``` message. 

roStorySend和roCreate消息联合用于提示器实现。roCreate消息以运行顺序将所有故事发送到提示器(强制播放列表构造)，这包括所有故事，而不仅仅是包含提示器的MOS ID的故事。这个工作流建立了一个所有故事ID和指针的列表，其顺序是它们将为相关的运行顺序进行播放。提示器使用此信息对```<roStorySend>```消息中发送的故事信息进行排序。

RO messages, such as ```<roCreate>``` , ```<roStoryInsert>```, ```<roStoryDelete>```, etc. should be sent before the ```<roStorySend>```messages.  ```<roStorySend>```  messages can be sent alone after the story is initially referenced in a RO message (e.g. after  ```<roCreate>```  or ```<roStoryInsert>```,) if only the body of the story has changed and not its position within the Running Order.

在```<roStorySend>```消息之前发送RO消息，如```<roCreate>```， ```<roStoryInsert>```， ```<roStoryDelete>```等。```<roStorySend>```消息可以在RO消息中最初引用该故事之后单独发送(例如在```<roCreate>```或```<roStoryInsert>```之后)，如果故事的主体发生了变化，而不是它在运行顺序中的位置发生了变化。

```
<mos>
   <mosID>prompt.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>507891</messageID>
   <roStorySend>
      <roID>96857485</roID>
      <storyID>5983A501:0049B924:8390EF1F</storyID>
      <storySlug>Show Open</storySlug>
      <storyNum>C8</storyNum>
      <storyBody>
         <storyPresenter>Suzie</storyPresenter>
         <storyPresenterRR>10</storyPresenterRR>
         <p>
            <pi> Smile </pi>
         </p>
         <p> Good Evening, I'm Suzie Humpries </p>
         <storyPresenter>Chet </storyPresenter>
         <storyPresenterRR>12</storyPresenterRR>
         <p> - and I'm Chet Daniels, this is the 5PM news on Monday November 5th.</p>
         <p>First up today - a hotel fire downtown</p>
         <storyItem>
            <itemID>1</itemID>
            <itemSlug>Hotel Fire vo</itemSlug>
            <objID>M000705</objID>
            <mosID>testmos</mosID>
            <itemEdStart>0</itemEdStart>
            <itemEdDur>800</itemEdDur>
            <itemUserTimingDur>310</itemUserTimingDur>
            <macroIn>c01/l04/dve07</macroIn>
            <macroOut>r00</macroOut>
            <mosExternalMetadata>
               <mosScope>PLAYLIST</mosScope>
               <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <transitionMode>2</transitionMode>
                  <transitionPoint>463</transitionPoint>
                  <source>a</source>
                  <destination>b</destination>
               </mosPayload>
            </mosExternalMetadata>
         </storyItem>
         <p>...as you can see, the flames were quite high. </p>
      </storyBody>
      <mosExternalMetadata>
         <mosScope>PLAYLIST</mosScope>
         <mosSchema>http://NCSA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
         <mosPayload>
            <Owner>SHOLMES</Owner>
            <changedBy>MPalmer</changedBy>
            <length>463</length>
            <show>10 pm</show>
         </mosPayload>
      </mosExternalMetadata>
   </roStorySend>
</mos>

```
**Example – roStorySend with ReadMEMAsDescription set to true**

```
<mos>
   <mosID>prompt.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>507891</messageID>
   <roStorySend>
      <roID>96857485</roID>
      <storyID>5983A501:0049B924:8390EF1F</storyID>
      <storySlug>Show Open</storySlug>
      <storyNum>C8</storyNum>
      <storyBody Read1stMEMasBody=”true”></storyBody>
      <mosExternalMetadata>
         <mosScope>PLAYLIST</mosScope>
         <mosSchema>http://NCSA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
         <mosPayload>
            <?xml version="1.0" encoding="iso-8859-1" standalone="yes"?>
            <NewsML>
               <!--Processed by DeltaToNewsML rev1c-->
               <Catalog Href="http://www.afp.com/dtd/AFPCatalog.xml"/>
               <NewsEnvelope>
                  <DateAndTime>20030319T000031Z</DateAndTime>
                  <NewsService FormalName="FRSGL"/>
                  <Priority FormalName="3"/>
               </NewsEnvelope>
               <NewsItem>
                  <Identification>
                     <NewsIdentifier>
                        <ProviderId>ap.org</ProviderId>
                        <DateId>20030319</DateId>
                        <NewsItemId>000031-TX-LNH41</NewsItemId>
                        <RevisionId PreviousRevision="0" 
Update="N">1</RevisionId>
                        <PublicIdentifier>urn:newsml:afp.com:20030319:000031-TX-
LNH41:1</PublicIdentifier>
                     </NewsIdentifier>
                     <NameLabel>Irak-Onu</NameLabel>
                     <Label>
                        <LabelType FormalName="SequenceNumber"/>
                        <LabelText>21</LabelText>
                     </Label>
                  </Identification>
                  <NewsManagement>
                     <NewsItemType FormalName="News"/>
                     <FirstCreated>20030319T000031Z</FirstCreated>
                     <ThisRevisionCreated>20030319T000031Z</ThisRevisionCreated>
                     <Status FormalName="Usable"/>
                  </NewsManagement>
                  <NewsComponent>
                     <NewsLines>
                        <HeadLine> Israel to Push Even Deeper Into Lebanon</HeadLine>
                        <DateLine> JERUSALEM (AP) </DateLine>
                        <CopyrightLine>© 2006 AP</CopyrightLine>
                        <SlugLine>Israel at war with Lebanon </SlugLine>
                     </NewsLines>
                     <AdministrativeMetadata>
                        <Provider>
                           <Party FormalName="AFP"/>
                        </Provider>
                        <Creator>
                           <Party FormalName="BUR"/>
                        </Creator>
                     </AdministrativeMetadata>
                     <DescriptiveMetadata>
                        <Language FormalName="fr-FR"/>
                        <SubjectCode>
                           <Subject Vocabulary="urn:newsml:afp.com:20011001:AFPCatCodes:1" FormalName="I"/>
                        </SubjectCode>
                        <SubjectCode>
                           <Subject Vocabulary="urn:newsml:afp.com:20011001:AFPCatCodes:1" FormalName="P"/>
                        </SubjectCode>
                        <SubjectCode>
                           <Subject FormalName="11000000"/>
                        </SubjectCode>
                        <Property FormalName="Location">
                           <Property FormalName="Country" Value="IRQ"/>
                           <Property FormalName="City" Value="BAGDA"/></Property>
                     </DescriptiveMetadata>
                     <ContentItem>
                        <MediaType FormalName="Text"/>
                        <Format FormalName="bcNITF2.5"/>
                        <Characteristics>
                           <Property FormalName="WordCount" Value="823"/>
                        </Characteristics>
                        <DataContent>
                           <p> JERUSALEM (AP) -- Israel's Security Cabinet overwhelmingly decided Wednesday to send troops deeper into Lebanon in a major expansion of the ground war - an attempt to further damage Hezbollah and score quick battlefield victories before a cease-fire is imposed.</p>
                           <p>The move came as fierce fighting was reported overnight with Hezbollah militants, and Arab broadcaster Al-Jazeera reported 11 Israeli soldiers had been killed in what would be the deadliest day for Israeli troops in Lebanon in four weeks of fighting.</p>
                           <p>A minister who spoke on condition of anonymity because he was not authorized to give details, said the offensive would not begin for two or three days so as not interfere with efforts to broker a cease-fire at the United Nations. However, senior military officials said it would start far quicker than that.</p>
                           <p>Soon after the Cabinet voted 9-0 with three abstentions, a column of Israeli tanks and armored vehicles crossed into southern Lebanon and took up positions.</p>
                           <p>The Cabinet decision was risky. Israel could set itself up for new criticism that it is sabotaging diplomatic efforts, particularly after Lebanon offered to deploy its own troops in the border area.</p>
                           <p>A wider ground offensive also might do little to stop Hezbollah rocket fire on Israel, while sharply increasing the already-high number of casualties among Israeli troops.</p>
                           <p>Since the fighting began, at least 700 people have died on the Lebanese side. The Israeli toll stood at 103 killed - including 36 civilians.</p>
                           <p>In the six-hour meeting, Cabinet officials were told a new offensive could mean 100 to 200 more military deaths, a participant said on condition of anonymity because he was not authorized to brief reporters. At least 67 Israeli soldiers have been confirmed killed.</p>
                           <p>Secretary of State Condoleezza Rice and Prime Minister Ehud Olmert spoke by telephone for a half-hour during the meeting, Israeli officials said. Olmert told the ministers the offensive will be accompanied by a diplomatic initiative, based on a U.S.-French truce proposal that would take Lebanon's concerns into account, a participant in the meeting said.</p>
                           <p>Under the army's plan, troops would push to Lebanon's Litani River, about 18 miles from the border. Olmert and Defense Minister Amir Peretz will decide on the timing of the new push, said Trade Minister Eli Yishai, a member of the Security Cabinet.</p>
                           <p>&quot;The assessment is it will last 30 days," Yishai said afterward. "I think it is wrong to make this assessment. I think it will take a lot longer, &quot; added Yishai, who had abstained in the vote..</p>
                           <p>The offensive won't require a new call-up of reserves, Cabinet officials said. The government approved a call-up of some 30,000 reservists earlier this month.</p>
                           <p>More than 10,000 troops are in Lebanon, many of them regular soldiers. They are fighting in a four-mile stretch, and have encountered fierce resistance from Hezbollah.</p>
                           <p>The decision on the wider offensive came a day after the commander of Israeli forces in Lebanon was sidelined in an unusual midwar shake-up - another sign of the growing dissatisfaction with the military, which has been unable to stop Hezbollah's rocket barrages.</p>
                           <p>The army denied it was dissatisfied with Maj. Gen. Udi Adam, but military commentators said the commander was seen as too slow and cautious. The deputy chief of staff, Maj. Gen. Moshe Kaplinski, was appointed to oversee the Lebanon fighting.</p>
                           <p>At least six missiles fired from Israeli ships slammed into Beirut's southern suburbs as Israel continued its sporadic attacks on Shiite neighborhoods and Hezbollah strongholds, police said. Smoke and dust rising over several square blocks.</p>
                           <p>At least six missiles fired from Israel ships slammed into the south Beirut suburbs Wednesday, as residents were conducting a funeral for some of the 41 victims killed in Israeli airstrikes there three days earlier, police said.</p>
                           <p>About a mile away, some 400 people marched in a funeral procession for 30 of the 41 killed in an Israeli airstrike Monday. They carried the bodies draped in Lebanon's green, red and white flag and chanted, &quot;Death to America! Death to Israel!&quot;.</p>
                           <p>The Israeli military has declared a no-drive zone south of the Litani and threatened to blast any moving vehicles. Country roads and highways were deserted. In the Lebanese coastal city of Tyre, only pedestrians ventured into the streets.</p>
                           <p>The Al-Jazeera report said 11 Israeli soldiers were killed in heavy fighting with Hezbollah guerrillas near the border. The Israeli army declined to comment on the report but had said earlier that 15 soldiers were wounded in overnight clashes.</p>
                           <p>bur-jr/prh </p>
                           <p/>
                        </DataContent>
                     </ContentItem>
                  </NewsComponent>
               </NewsItem>
            </NewsML>
         </mosPayload>
      </mosExternalMetadata>
   </roStorySend>
</mos>
```

### 3.8.2 roElementStat - Status of a Single Element in a MOS Running Order MOS运行顺序中单个元件的状态

**Purpose 目的**

The roElementStat message with an attribute of “STORY” is a method for the MOS to update the NCS on the status of any Story.  

带有“STORY”属性的roElementStat消息是MOS根据故事状态更新NCS的方法。

This message is a member of both profile 2 and 4.  For use with profile 4 only an Element attribute of “STORY” is used .

此消息是配置文件2和配置文件4的成员。对于配置文件4，只使用了一个元素属性“STORY”。

**Response 响应**

roAck

**Port 端口**
MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
    mosID
    ncsID
    messageID
    roElementStat (element = {STORY}) 
       roID
       storyID?
       itemID
       objID?
       itemChannel?
       status
       time
```

**Syntax 句法**
```
<!ELEMENT roElementStat (roID, storyID?, itemID, objID?, itemChannel?, status, time)>
<!ATTLIST roElementStat element CDATA  #REQUIRED>
```

**Example Story Status**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>506702</messageID>
   <roElementStat element = “STORY”> 
      <roID>5PM</roID>
      <storyID>HOTEL FIRE </storyID>
      <status>PLAY</status>
      <time>1999-04-11T14:13:53</time>
  </roElementStat> 
</mos>
```

## 3.9 MOS RO/Content List Modification RO/内容列表修改

### 3.9.1 roReqStoryAction – MOS requests action on NCS story MOS请求对NCS故事采取行动

**Purpose 目的**

roReqStoryAction allows a MOS to request that the NCS create, modify, delete, or move a story in the NCS.  This is a request only.  A NACK response is perfectly valid and must be anticipated.  It is possible that an ACK condition may never be returned by the NCS.

roReqStoryAction允许MOS请求NCS创建、修改、删除或移动NCS中的故事。这只是一个请求。NACK响应是完全有效的，必须预料到。NCS可能永远不会返回ACK条件。

Operation	“operation” attribute
Create a Story(s)	“NEW”
Modify a Story	“UPDATE”
Delete a Story	“DELETE”
Move a Story(s)	“MOVE”

Operation	In element_target	In element_source
Create a Story(s)	A storyID specifying the story before which the source stories are inserted	One or more stories to be inserted
Move a Story(s)	A storyID specifying the story before which the source stories are moved	One or more storyIDs specifying the stories to be moved

A “NEW” operation creates a new Story. The MOS will specify where the story(s) will be place within the specified running order.  If the MOS does not specify, then it will be up to the NCS.

“NEW”操作创建一个新的Story。MOS将指定故事将在指定的运行顺序中放置的位置。如果MOS没有指定，那么将由NCS决定。

 An “UPDATE” operation replaces an existing Story in the specified running order.

“更新”操作以指定的运行顺序替换现有故事。

A “DELETE” operation deletes an existing Story in the specified running order.

“删除”操作按指定的运行顺序删除现有故事。

A “MOVE” operation moves an existing Story(s) in the specified running order.

“移动”操作按照指定的运行顺序移动一个或多个现有故事。

An NCS may choose to report an operation as successful even if it does not fulfil the entire request. 

一个NCS可以选择报告一个成功的操作，即使它没有完成整个请求。

**Response 响应**

roAck         	
 
If the specified action cannot be completed, the NCS sends a NACK message

如果不能完成指定的操作，NCS发送NACK消息

with ```<roStatus>``` containing a reason for the error.

```<roStatus>```包含错误原因。
 
If the specified action is successfully completed, the NCS sends an ACK message. If the operation is “NEW,” the storyID will be in roStatus.

如果指定的操作成功完成，NCS将发送ACK消息。如果操作是“NEW”，storyID就会在roStatus中。

**Subsequent Messages 后续消息**

There are three possible sequences of messages that are sent by the NCS if the operation is successfully completed:.

如果操作成功完成，NCS发送的消息有三种可能的序列。

1. If the operation is “NEW,” the NCS will send a ```<roStoryInsert>``` message or the equivalent ```<roElementAction> ```message to the MOS. It may then also send a ```<roStorySend>``` roStorySend message for the Story.

如果操作是“NEW”，NCS将向MOS发送一个```<roStoryInsert>```消息或等价的```<roElementAction>```消息。然后它也可以为该报道发送```<roStorySend>``` roStorySend消息。

2. If the operation is “UPDATE,” the NCS will send a ```<roStoryReplace>``` message or the equivalent ```<roElementAction>``` message to the MOS. It may then also send a ```<roStorySend>``` message for the Story.

如果操作是“UPDATE”，NCS将向MOS发送一个```<roStoryReplace>```消息或等价的```<roElementAction>```消息。然后它也可以为该报道发送一个```<roStorySend>```消息。

3. If the operation is “DELETE,” the NCS will send a ```<roStoryDelete>``` message or the equivalent ```<roElementAction>``` roElementAction message to the MOS.

如果操作是“DELETE”，NCS将向MOS发送```<roStoryDelete>```消息或等价的```<roElementAction>``` roElementAction消息。

4.If the operation is “MOVE” the NCS will send a ```<roStoryMove>``` message or the equivalent ```<roElementAction>``` message to the MOS.  If may then also send a ```<roStorySend>``` message for the Story(s).

如果操作是" MOVE "， NCS将向MOS发送```<roStoryMove>```消息或等效的```<roElementAction>```消息。如果也可以发送一个```<roStorySend>```消息的故事。

5.LeaseLock is defined as time in seconds that a MOS requests a lock on a particular story from the NCS.  The MOS must send a subsequent action message after the first leaseLock message has been sent, but before the original leaseLock message has expired.  If the the leaseLock message has expired then the NCS will take back control of the story from the MOS.  

LeaseLock定义为MOS向NCS请求对特定故事进行锁的时间(以秒为单位)。在发送第一个leaseLock消息后，在原始leaseLock消息过期之前，MOS必须发送后续的动作消息。如果leaseLock消息已经过期，那么NCS将从MOS手中收回故事的控制权。

**Port 端口**

MOS Upper  Port (10541) – Running Order

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roReqStoryAction  (operation = {NEW, UPDATE, DELETE, MOVE} leaseLock = {duration} username)
      roStorySend
      roID
        element_target?
      	storyID
itemID?
        element_source?
story + item + or storyID + itemID
                   storyID
                   storySlug?
                   storyNum?
                   storyBody (Read1stMEMasBody)
                      storyPresenter*
                      storyPresenterRR*
                      p*
                         em*
                         tab*
                         pi*
                         pkg*
                         b*
                         I*
                         u*
                         storyItem*
                            itemID
                            itemSlug?
                            objID
                            mosID
                 mosAbstract?
       objPaths?
 	objPath*
			objProxyPath*
                                objMetadataPath
                            itemChannel?
                            itemEdStart?
                            itemEdDur?            
                            itemUserTimingDur?
                            itemTrigger?
                            macroIn?
                            macroOut?
                                       mosExternalMetadata*
           mosExternalMetadata*
```

**Syntax 句法**
```
<!ELEMENT roReqStoryAction (roStorySend)>
<!ATTLIST roReqStoryAction
		operation CDATA #REQUIRED
		leaseLock CDATA #IMPLIED
		username  CDATA #IMPLIED
> 
<!ELEMENT roStorySend (roID, element_target?, element_source, storyID, storySlug?, storyNum?, storyBody, mosExternalMetadata*)>
<!ELEMENT element_target  (storyID, itemID?)>
<!ELEMENT element_source  (story+ | item+ | storyID+ | itemID+)>
<!ELEMENT storyBody ((storyPresenter*, storyPresenterRR*, p*, storyItem*)*)>
<!ATTLIST storyBody Read1stMEMasBody CDATA #IMPLIED>
<!ELEMENT storyPresenter (#PCDATA)>
<!ELEMENT storyPresenterRR (#PCDATA)>
<!ELEMENT storyItem (itemID, itemSlug?, objID, mosID, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
<!ELEMENT objPaths? (objPath?, objProxyPath?, objMetadataPath)>
<!ELEMENT objPath (#PCDATA)>
<!ELEMENT objProxyPath (#PCDATA)>
<!ELEMENT objMetadataPath (#PCDATA)> 
<!ELEMENT p (#PCDATA | em | tab | pi | pkg | b | i | u)*>  
<!ELEMENT pi (#PCDATA |  b | i | u)*>  
<!ELEMENT pkg (#PCDATA |  b | i | u)*>  
<!ELEMENT b (#PCDATA |  i | u)*>  
<!ELEMENT i (#PCDATA |  b | u)*>  
<!ELEMENT u (#PCDATA |  b | i)*>
```
**Example – Move**
This moves story with ID=12 before story with ID=2 in the running order.

这会将ID=12的故事在运行顺序中移到ID=2的故事之前。

```
<mos>
   <mosID>prompt.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>507891</messageID>
   <roReqStoryAction operation=”MOVE” leaseLock=”2” username=”jbob”>
      <roStorySend>
         <roID>96857485</roID>
         <element_target>
            <storyID>2</storyID>
         </element_target>
         <element_source>
            <storyID>12</storyID>
         </element_source>
      </roStorySend>
   </roReqStoryAction>
</mos>
```

This moves stories with ID=7 and ID=12 before story with ID=2 in the running order.

这样，在运行顺序中，ID=7和ID=12的文章会排在ID=2的文章之前。

```
<mos>
   <mosID>prompt.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>507891</messageID>
   <roReqStoryAction operation=”MOVE” leaseLock=”2” username=”jbob”>
      <roStorySend>
   <roID>96857485</roID>
   <element_target>
       <storyID>2</storyID>
   </element_target>
        <element_source>
            <storyID>7</storyID>
            <storyID>12</storyID>
       </element_source>
     </roStorySend>
   </roReqStoryAction>
</mos>
```

**Example – Create 示例-创建**
```
<mos>
   <mosID>prompt.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>507891</messageID>
   <roReqStoryAction operation=”NEW” leaseLock=”2” username=”jbob”>
      <roStorySend>
         <roID>96857485</roID>
         <element_target>
            <storyID>2</storyID>
         </element_target>
         <element_source>
            <story>
               <storyID></storyID>
               <storySlug>Show Open</storySlug>
               <storyNum>C8</storyNum>
               <storyBody>
                  <storyPresenter>Suzie</storyPresenter>
                  <storyPresenterRR>10</storyPresenterRR>
                  <p>
                     <pi> Smile </pi>
                  </p>
                  <p> Good Evening, I'm Suzie Humpries </p>
                  <storyPresenter>Chet </storyPresenter>
                  <storyPresenterRR>12</storyPresenterRR>
                  <p> - and I'm Chet Daniels, this is the 5PM news on Monday November 5th.</p>
                  <p>First up today - a hotel fire downtown</p>
                  <storyItem>
                     <itemID>1</itemID>
                     <itemSlug>Hotel Fire vo</itemSlug>
                     <objID>M000705</objID>
                     <mosID>testmos</mosID>
                     <itemEdStart>0</itemEdStart>
                     <itemEdDur>800</itemEdDur>
                     <itemUserTimingDur>310</itemUserTimingDur>
                     <macroIn>c01/l04/dve07</macroIn>
                     <macroOut>r00</macroOut>
                     <mosExternalMetadata>
                        <mosScope>PLAYLIST</mosScope>
                        <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
                        <mosPayload>
                           <Owner>SHOLMES</Owner>
                           <transitionMode>2</transitionMode>
                           <transitionPoint>463</transitionPoint>
                           <source>a</source>
                           <destination>b</destination>
                        </mosPayload>
                     </mosExternalMetadata>
                  </storyItem>
                  <p>...as you can see, the flames were quite high. </p>
               </storyBody>
               <mosExternalMetadata>
                  <mosScope>PLAYLIST</mosScope>
                  <mosSchema>http://NCSA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
                  <mosPayload>
                     <Owner>SHOLMES</Owner>
                     <changedBy>MPalmer</changedBy>
                     <length>463</length>
                     <show>10 pm</show>
                  </mosPayload>
               </mosExternalMetadata>
            </story>
         </element_source>
      </roStorySend>
   </roReqStoryAction>
</mos>
```

**Example – Modify 示例-修改**
```
<mos>
   <mosID>prompt.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>507891</messageID>
   <roReqStoryAction operation=”UPDATE” leaseLock=”2” username=”jbob”>
      <roStorySend>
         <roID>96857485</roID>
         <storyID>5983A501:0049B924:8390EF1F</storyID>
         <storySlug>Show Open</storySlug>
         <storyNum>C8</storyNum>
         <storyBody>
            <storyPresenter>Suzie</storyPresenter>
            <storyPresenterRR>10</storyPresenterRR>
            <p>
               <pi> Smile </pi>
            </p>
            <p> Good Evening, I'm Suzie Humpries </p>
            <storyPresenter>Chet </storyPresenter>
            <storyPresenterRR>12</storyPresenterRR>
            <p> - and I'm Chet Daniels, this is the 5PM news on Monday November 6th.</p>
            <p>First, an update on the hotel fire downtown.</p>
            <storyItem>
               <itemID>1</itemID>
               <itemSlug>Hotel Fire Update vo</itemSlug>
               <objID>M000710</objID>
               <mosID>testmos</mosID>
               <itemEdStart>0</itemEdStart>
               <itemEdDur>1600</itemEdDur>
               <itemUserTimingDur>310</itemUserTimingDur>
               <macroIn>c01/l04/dve07</macroIn>
               <macroOut>r00</macroOut>
               <mosExternalMetadata>
                  <mosScope>PLAYLIST</mosScope>
                  <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
                  <mosPayload>
                     <Owner>SHOLMES</Owner>
                     <transitionMode>2</transitionMode>
                     <transitionPoint>463</transitionPoint>
                     <source>a</source>
                     <destination>b</destination>
                  </mosPayload>
               </mosExternalMetadata>
            </storyItem>
            <p>...The police are still looking for clues. </p>
         </storyBody>
         <mosExternalMetadata>
            <mosScope>PLAYLIST</mosScope>
            <mosSchema>http://NCSA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
            <mosPayload>
               <Owner>SHOLMES</Owner>
               <changedBy>MPalmer</changedBy>
               <length>463</length>
               <show>10 pm</show>
            </mosPayload>
         </mosExternalMetadata>
      </roStorySend>
   </roReqStoryAction>
</mos>
```

**Example – Delete 示例-删除**
```
<mos>
   <mosID>prompt.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>507891</messageID>
   <roReqStoryAction operation="DELETE" leaseLock=”2” username=”jbob”>
      <roStorySend>
         <roID>96857485</roID>
         <storyID>5983A501:0049B924:8390EF1F</storyID>
         <storyBody/>
      </roStorySend>
   </roReqStoryAction>
</mos>
```

# 4 Other messages and data structures 其他消息和数据结构

## 4.1 Other messages and data structures 其他消息和数据结构

### 4.1.1 heartbeat - Connection Confidence Indicator 

**Purpose 目的**

The heartbeat message is sent for the purpose of verifying network and application continuity. 

发送心跳消息的目的是验证网络和应用的连续性。

**Response 响应**

heartbeat 

**Port 端口**
MOS Lower Port (10540) - Media Object Metadata
MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   heartbeat
      time
```

**Syntax 句法**
```
<!ELEMENT heartbeat (time)> 
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>9988</messageID>
   <heartbeat>
      <time>2009-04-11T17:20:42</time>
   </heartbeat>
</mos>
```

### 4.1.2 reqMachInfo - Request Machine Information 请求机器信息

**Purpose 目的**

The reqMachInfo message is a method for an NCS or MOS to determine more information about its counterpart. 

reqMachInfo消息是NCS或MOS确定其对应方的更多信息的方法。

**Response 响应**

listMachInfo 

**Port 端口**

MOS Lower Port (10540) - Media Object Metadata
MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   reqMachInfo 
```

**Syntax 句法**
```
<!ELEMENT reqMachInfo EMPTY> 
```

**Example 示例**
```
<mos>
  <mosID>aircache.newscenter.com</mosID>
  <ncsID>ncs.newscenter.com</ncsID>
  <messageID>3940</messageID>
  <reqMachInfo/>
</mos>
```

### 4.1.3 listMachInfo - Machine Description List

**Purpose 目的**

The listMachInfo message is a method for an NCS or MOS to send information about itself. 

listMachInfo消息是NCS或MOS发送自身信息的方法。

**Response 响应**

None 

**Port 端口**

MOS Lower Port (10540) - Media Object Metadata
MOS Upper Port (10541) - Running Order 

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   listMachInfo
       manufacturer
       model
       hwRev
       swRev
       DOM
       SN
       ID
       time
       opTime?
       mosRev
       supportedProfiles (deviceType = (MOS, NCS))
         mosProfile (number = (0))
         mosProfile (number = (1))
         mosProfile (number = (2))
         mosProfile (number = (3))
         mosProfile (number = (4))
         mosProfile (number = (5))
         mosProfile (number = (6))
         mosProfile (number = (7)) 
       defaultActiveX*
            mode
            controlFileLocation
            controlSlug
            controlName
            controlDefaultParams
       mosExternalMetadata* 
```

NOTE:  No two ```<defaultActiveX>``` elements can have the same ```<mode>``` value.

注意:没有两个```< defaultacvex >```元素可以具有相同的```<mode>``值。

**Syntax 句法**
```
<!ELEMENT listMachInfo (manufacturer, model, hwRev, swRev, DOM, SN, ID, time, opTime?, mosRev, supportedProfiles, defaultActiveX*, mosExternalMetadata*)> 
<!ELEMENT supportedProfiles (mosProfile)>
<!ELEMENT mosProfile (#PCDATA)
<!ATTLIST supportedProfiles deviceType CDATA #REQUIRED>
<!ATTLIST mosProfile number CDATA #REQUIRED>
<!ELEMENT defaultActiveX (mode, controlFileLocation, controlSlug, controlName, controlDefaultParams)>
```

**Example 例子**

This is an example of a NCS reply to the reqMachInfo message

这是一个NCS回复reqMachInfo消息的例子

```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID>6331</messageID>
   <listMachInfo>
      <manufacturer>RadioVision, Ltd.</manufacturer>
      <model>TCS6000</model>
      <hwRev></hwRev>
      <swRev>2.1.0.37</swRev>
      <DOM></DOM>
      <SN>927748927</SN>
      <ID>airchache.newscenter.com</ID>
      <time>2009-04-11T17:20:42</time>
      <opTime>2009-03-01T23:55:10</opTime>
      <mosRev>2.8.2</mosRev>
      <supportedProfiles deviceType=”NCS”>
         <mosProfile number=”0”>YES</mosProfile>
         <mosProfile number=”1”>YES</mosProfile>
         <mosProfile number=”2”>YES</mosProfile>
         <mosProfile number=”3”>YES</mosProfile>
         <mosProfile number=”4”>YES</mosProfile>
         <mosProfile number=”5”>YES</mosProfile>
         <mosProfile number=”6”>YES</mosProfile>
         <mosProfile number=”7”>YES</mosProfile>
      </supportedProfiles>
      <defaultActiveX>
         <mode>CONTAINED</mode>
         <controlFileLocation>\\MOSDEVICE\Controls\</controlFileLocation>
         <controlSlug>Contained Control</controlSlug>
         <controlName>contained.containedCTRL.1</controlName>
         <controlDefaultParams>URL=http://containedcontrolpage.com</controlDefaultParams>
      </defaultActiveX>
      <defaultActiveX>
         <mode>MODAL</mode>
         <controlFileLocation>\\MOSDEVICE\Controls\</controlFileLocation>
         <controlSlug>MODAL Control</controlSlug>
         <controlName>modal.modalCTRL.1</controlName>
         <controlDefaultParams></controlDefaultParams>
      </defaultActiveX>
   </listMachInfo>
</mos>
```

This is an example of a MOS reply to the reqMachInfo message

这是一个MOS回复reqMachInfo消息的例子

```
<mos>
    <mosID>aircache.newscenter.com</mosID>
    <ncsID>ncs.newscenter.com</ncsID>
    <messageID>6331</messageID>
    <listMachInfo>
        <manufacturer>RadioVision, Ltd.</manufacturer>
        <model>TCS6000</model>
        <hwRev></hwRev>
        <swRev>2.1.0.37</swRev>
        <DOM></DOM>
        <SN>927748927</SN>
        <ID>airchache.newscenter.com</ID>
        <time>2009-04-11T17:20:42</time>
        <opTime>2009-03-01T23:55:10</opTime>
        <mosRev>2.8.2</mosRev>
        <supportedProfiles deviceType=”MOS”>
            <mosProfile number=”0”>YES</mosProfile>
            <mosProfile number=”1”>YES</mosProfile>
            <mosProfile number=”2”>YES</mosProfile>
            <mosProfile number=”3”>YES</mosProfile>
            <mosProfile number=”4”>YES</mosProfile>
            <mosProfile number=”5”>YES</mosProfile>
            <mosProfile number=”6”>YES</mosProfile>
            <mosProfile number=”7”>YES</mosProfile>
        </supportedProfiles>
        <defaultActiveX>
            <mode>CONTAINED</mode>
            <controlFileLocation>\\MOSDEVICE\Controls\</controlFileLocation>
            <controlSlug>Contained Control</controlSlug>
            <controlName>contained.containedCTRL.1</controlName>
            <controlDefaultParams>URL=http://containedcontrolpage.com</controlDefaultParams>
        </defaultActiveX>
        <defaultActiveX>
            <mode>MODAL</mode>
            <controlFileLocation>\\MOSDEVICE\Controls\</controlFileLocation>
            <controlSlug>MODAL Control</controlSlug>
            <controlName>modal.modalCTRL.1</controlName>
            <controlDefaultParams></controlDefaultParams>
        </defaultActiveX>
    </listMachInfo>
</mos>
```

This is an example of a device acting as a NCS and a MOS and its reply to the reqMachInfo message

这是一个设备作为NCS和MOS以及它对reqMachInfo消息的回复的例子

```
<mos>
    <mosID>aircache.newscenter.com</mosID>
    <ncsID>ncs.newscenter.com</ncsID>
    <messageID>6331</messageID>
    <listMachInfo>
        <manufacturer>RadioVision, Ltd.</manufacturer>
        <model>TCS6000</model>
        <hwRev></hwRev>
        <swRev>2.1.0.37</swRev>
        <DOM></DOM>
        <SN>927748927</SN>
        <ID>airchache.newscenter.com</ID>
        <time>2009-04-11T17:20:42</time>
        <opTime>2009-03-01T23:55:10</opTime>
        <mosRev>2.8.2</mosRev>
        <supportedProfiles deviceType=”MOS”>
            <mosProfile number=”0”>YES</mosProfile>
            <mosProfile number=”1”>YES</mosProfile>
            <mosProfile number=”2”>YES</mosProfile>
            <mosProfile number=”3”>YES</mosProfile>
            <mosProfile number=”4”>YES</mosProfile>
            <mosProfile number=”5”>YES</mosProfile>
            <mosProfile number=”6”>YES</mosProfile>
            <mosProfile number=”7”>YES</mosProfile>
        </supportedProfiles>
        <supportedProfiles deviceType=”NCS”>
            <mosProfile number=”0”>YES</mosProfile>
            <mosProfile number=”1”>YES</mosProfile>
            <mosProfile number=”2”>YES</mosProfile>
            <mosProfile number=”3”>YES</mosProfile>
            <mosProfile number=”4”>YES</mosProfile>
            <mosProfile number=”5”>YES</mosProfile>
            <mosProfile number=”6”>YES</mosProfile>
            <mosProfile number=”7”>YES</mosProfile>
        </supportedProfiles>
        <defaultActiveX>
            <mode>CONTAINED</mode>
            <controlFileLocation>\\MOSDEVICE\Controls\</controlFileLocation>
            <controlSlug>Contained Control</controlSlug>
            <controlName>contained.containedCTRL.1</controlName>
            <controlDefaultParams>URL=http://containedcontrolpage.com</controlDefaultParams>
        </defaultActiveX>
        <defaultActiveX>
            <mode>MODAL</mode>
            <controlFileLocation>\\MOSDEVICE\Controls\</controlFileLocation>
            <controlSlug>MODAL Control</controlSlug>
            <controlName>modal.modalCTRL.1</controlName>
            <controlDefaultParams></controlDefaultParams>
        </defaultActiveX>
    </listMachInfo>
</mos>
```

### 4.1.4 mosExternalMetadata – External Metadata

**Purpose 目的**

The mosExternalMetadata block can appear in several messages as a mechanism for transporting additional metadata, independent of schema or DTD.

mosExternalMetadata块可以作为一种传输额外元数据的机制出现在多个消息中，独立于模式或DTD。

**Behavior 行为**

The value of the ```<mosScope>``` tag implies through what production processes the mosExternalMetadata information will travel.

```<mosScope>```标记的值意味着mosExternalMetadata信息将通过什么生产过程传输。

A scope of “OBJECT” implies this information is generally descriptive of the object and appropriate for queries.

“对象”的范围意味着该信息通常是描述对象的，适合查询。

A scope of “STORY” suggests this information may determine how the Object is used in a Story.  For instance, Intellectual Property Management.  This information will be stored and used with the Story.

“故事”的范围表明，该信息可能决定该对象在故事中如何使用。例如，知识产权管理。这些信息将被存储并与报道一起使用。

A scope of “PLAYLIST” suggests this information is specific to describing how the Object is to be published, rendered, or played to air and thus, will be included in the Playlist in addition to the Story.

“播放列表”的范围表明此信息是特定于描述如何发布、渲染或播放对象，因此，将包括在故事之外的播放列表中。

This mechanism allows devices to roughly filter external metadata and selectively apply it to different production processes and outputs.  Specifically, it is neither advisable nor appropriate to send large amounts of inappropriate metadata to the Playlist in roCreate messages. In addition to these blocks of data being potentially very large, the Media Object Server is, presumably, already aware of this data.

这种机制允许设备粗略地过滤外部元数据，并有选择地将其应用于不同的生产过程和输出。具体来说，在roCreate消息中向播放列表发送大量不合适的元数据是不可取的，也是不合适的。这些数据块可能非常大，而且媒体对象服务器可能已经知道这些数据。

The value of the ```<mosSchema>``` tag will be descriptive of the schema used within the ```<mosPayload>```.  The value of ```<mosSchema>``` is implied to be a pointer or URL to the actual schema document.

```<mosSchema>```标签的值将描述```<mosPayload>```中使用的模式。```<mosSchema>```的值意味着是指向实际模式文档的指针或URL。

The contents of ```<mosPayload>``` must be well formed XML, regardless of the schema used.

```<mosPayload>```的内容必须是格式良好的XML，无论使用的模式是什么。

**Structural Outline 结构概述**
```
mosExternalMetadata
    mosScope?    
    mosSchema 
    mosPayload		 
```

**Syntax 句法**
```
<!ELEMENT mosExternalMetadata (mosScope?, mosSchema, mosPayload>
```

Note: The value of mosSchema is recommended to be a URL – the rightmost element of which is considered significant and uniquely identifying for the purposes of validation
 
**Example 例子**
```
<mosExternalMetadata>
    <mosScope>STORY</mosScope>
    <mosSchema>http://ncsA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
    <mosPayload>
        <Owner>SHOLMES</Owner>
        <ModTime>20010308142001</ModTime>
        <mediaTime>0</mediaTime>
        <TextTime>278</TextTime>
        <ModBy>LJOHNSTON</ModBy>
        <Approved>0</Approved>
        <Creator>SHOLMES</Creator>
    </mosPayload>
</mosExternalMetadata>
```

### 4.1.5 mosItemReference (or “item”) – Metadata block transferred by ActiveX Controls included in roCreate messages 由roCreate消息中包含的ActiveX控件传输的元数据块

**Purpose 目的**

The mosItemReference data block appears in the MOS Protocol as a subset of the roCreate command, but may also stand alone as a recommended mechanism for transferring Item information from an NCS ActiveX plug-in to the NCS.  It is implied that this format will also be included in the body of the Story and thus will be output in the roStorySend messages.

mosItemReference数据块作为roCreate命令的子集出现在MOS协议中，但也可以单独作为将项目信息从NCS ActiveX插件传输到NCS的推荐机制。这意味着这种格式也将包含在故事的主体中，因此将在roStorySend消息中输出。

**Behavior 行为**

The metadata in the mosItemReference is a description of how to execute playback or instantiation of an object, pointed to by the ```<objID>```.   The ```<mosID>``` is required for forced playlist construction, maintenance of the mosItemReferences within stories and for association with MOS ActiveX components.  The ```<mosAbstract>``` field provides a displayable abstract of the Object/Item, more verbose than the ```<itemSlug>```.  The ```<mosAbstract>``` may contain formatting.

mosItemReference中的元数据是如何执行对象的回放或实例化的描述，由```<objID>```指向。```<mosID>```是强制构建播放列表，维护故事中的mosItemReferences以及与MOS ActiveX组件的关联所必需的。```<mosAbstract>```字段提供了对象/项的可显示摘要，比```<itemSlug>```更详细。```<mosAbstract>```可以包含格式化。

It is recommended that vendor or site specific tags be included in the ```<mosExternalMetadata>``` structure, not in the body of the message.

**Structural Outline 结构概述**
```
item
    itemID
    itemSlug?
    objID
    mosID
    mosAbstract?
    objPaths?
    	objPath*
	objProxyPath*
           objMetadataPath
    itemChannel?
    itemEdStart?
    itemEdDur?
    itemUserTimingDur?
    itemTrigger?
    macroIn?
    macroOut?
    mosExternalMetadata*
```

**Syntax 句法**
```
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
```

**Example 例子**
```
<item>
    <itemID>1</itemID>
    <itemSlug>Man Bites Dog vo</itemSlug>
    <objID>34323</objID>
    <mosID>ncs.com</mosID>
    <mosAbstract>Man Bites Dog vo trt :48</mosAbstract>
    <objPaths>
        <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
        <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
        <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.wmv</objMetadataPath>
    </objPaths>
    <itemChannel>1</itemChannel>
    <itemEdStart>0</itemEdStart>
    <itemEdDur>1440</itemEdDur>
    <itemUserTimingDur>1310</itemUserTimingDur>
    <itemTrigger>manual</itemTrigger>
    <macroIn>2e9de</macroIn>
    <macroOut>2399a</macroOut>
    <mosExternalMetadata>
        <mosScope>PLAYLIST</mosScope>
        <mosSchema>http://mosA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
        <mosPayload>
            <source>production</source>
            <machine>A5</machine>
        </mosPayload>
        <mosExternalMetadata>
            <item>
```

### 4.1.6  messageID – Unique Identifier for Requests请求的唯一标识符

**Purpose 目的**

MOS messages which expect an answer from a recipient have a unique identifier as the value of a messageID field.
Repeated messages due to retry attempts will have the same messageID as the original message sent in the first attempt.

期望接收方回答的MOS消息有一个唯一标识符作为messageID字段的值。
由于重试尝试而重复的消息将具有与第一次尝试时发送的原始消息相同的messageID。

**Behavior 行为**

The messageID is useful in retry scenarios, when the NCS or the MOS Server is  resending identical messages.

当NCS或MOS服务器重新发送相同的消息时，messageID在重试场景中很有用。

Possible usage in retry scenario:重试场景的可用用法：

- The NCS sends a request (e.g. roElementAction) to the MOS Server.

NCS向MOS服务器发送一个请求(例如roElementAction)。

- The NCS receives no response within the timeout and therefore resets the connection.

NCS在超时时间内没有收到响应，因此重置连接。

- The NCS sends the same request a second time.

NCS第二次发送相同的请求

- The NCS cannot really know if the first sent message was processed by the MOS Server.

NCS不能真正知道第一个发送的消息是否被MOS服务器处理。

- Assume the MOS Server processed the first sent message. The MOS Server will receive the repeated request, but without a  messageID it could not know that it is a repeated request, as the requests had no identity. 

假设MOS服务器处理了第一个发送的消息。MOS服务器会收到重复的请求，但是如果没有messageID，它就不能知道这是一个重复的请求，因为这些请求没有标识。

- Therefore the MOS Server would be forced to process the repeated message, which will lead to an unwanted result in many cases.

因此，MOS服务器将被迫处理重复的消息，这在许多情况下会导致不必要的结果。

- When messageIDs are provided by the NCS the MOS Server can keep the messageIDs of the last received message(s). When it receives a message now, it can see from the messageID whether or not it processed this message already, as only messages having identicalmessageIDs are repeated messages.

当messageid由NCS提供时，MOS服务器可以保留上一次接收到的消息的messageid。当它现在接收到一条消息时，它可以从messageID看出它是否已经处理了这条消息，因为只有messageID相同的消息才是重复消息。

The scenario described is just one special situation of course, it is not relevant for messages which say “give me that piece of information” like the mosReqObj message. 

描述的场景当然只是一种特殊情况，它与说“给我那条信息”的消息(如mossreqobj消息)无关。

However, the messageID field was added to most messages because there might be other usages.

然而，messageID字段被添加到大多数消息中，因为可能有其他用途。

When debugging MOS integrations it will be helpful to see the messageID in the log files of both sides of a communication.

当调试MOS集成时，在通信双方的日志文件中查看messageID将很有帮助。

**Messages including a messageID field: 包含messageID字段的消息**

Messages used for requests, which expect an answer from a recipient, have a unique identifier in the messageID field.

用于请求的消息在messageID字段中有一个唯一的标识符，这些请求需要接收方的回答。

**Examples: roCreate, mosObj**

Messages used as response to a request have the same messageID as the request.

用于响应请求的消息与请求具有相同的messageID。

**Examples: mosAck, roAck**

Messages which are only repeated messages due to a retry attempt have the same messageID as the original message sent at the first try.

仅由于重试尝试而重复的消息与第一次尝试时发送的原始消息具有相同的messageID。

**Mandatory field:**

The messageID is a mandatory field in the messages that use the messageID tag.. However an empty messageID tag is allowed for messages when used in the ActiveX interface, as for the ActiveX interface there is no need for a unique identifier.

在使用messageID标签的消息中，messageID是一个必填字段。但是，当在ActiveX接口中使用消息时，允许消息使用空的messageID标签，因为对于ActiveX接口来说，不需要唯一的标识符

**Incrementing: 增值：**
 
The sender in a MOS communication increments the messageID by one for each new request it sends, the last used messageID must be persistent. The messageID wraps to 1 when the limit of the data type is reached.

在MOS通信中，发送方每发送一个新的请求，都会将messageID加1，并且最后一次使用的messageID必须是持久化的。当达到数据类型的限制时，messageID包装为1。

**Syntax 句法**
```
<!ELEMENT messageID (#PCDATA)>
```

The contents of the element must be a 32-bit signed integer, decimal or hexadecimal, with a value larger than or equal to 1.

元素的内容必须是32位有符号整数，十进制或十六进制，且值大于或等于1。

**Example 例子**
```
<messageID>437</messageID>
```

### 4.1.7 objPaths – Unambiguous pointers to media files 

**Purpose 目的**

The ```<objPaths>``` structure is intended to provide links to one or more renderings of a media object.  These links can be used, without ambiguity, and allows machines to fetch the media object as a file.  This, in effect, explicitly enables ”MOS Redirection” and new uses of media proxies.  

```<objPaths>```结构旨在提供一个或多个媒体对象渲染的链接。可以毫无歧义地使用这些链接，并允许机器将媒体对象作为文件获取。实际上，这显式地实现了“MOS重定向”和媒体代理的新用途。

The ```<objPaths>``` structure is an additional and optional component to be included within these existing structures:

```<objPaths>```结构是一个额外的可选组件，包含在这些现有结构中:

```
<mosObj>
<item>
```

**Behavior 行为**

This structure, embedded in mosObj and item structures, enables systems to retrieve foreign media files, both essence, proxy, and actual MOS Object XML.  The objPaths structure must contain : 

该结构嵌入在mosObj和item结构中，使系统能够检索外部媒体文件，包括本质文件、代理文件和实际的MOS对象XML。objPaths结构必须包含:

a) a single objPath, objProxyPath, or objMetadataPath field 
b) multiple objPath, objProxyPath, or objMetadataPath fields.

**Structural Outline 结构概述**
```
objPaths
    objPath*
    objProxyPath*
    objMetadataPath
```
**Syntax 句法**
```
<!ELEMENT objPaths (objPath*, objProxyPath*, objMetadataPath)>
<!ELEMENT objPath (#PCDATA)>
<!ELEMENT objProxyPath (#PCDATA)>
<!Element objMetadataPath (#PCDATA)>
```

**Example of the ```<objPaths>``` structure:**
```
<objPaths>
   <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
   <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
   <objMetadataPath techDescription=”MOS Object”>http://server/proxy/clip.xml</objMetadataPath>
</objPaths>
```

**Components of the ```<objPaths>``` structure are:**
```
<objPath> tag
<objProxyPath> tag
<objMetadataPath> tag
techDescription attribute
```

```<objPath>``` provides a path to a file object in a form intended for production or distribution. This path can be formatted as a UNC, HTTP or FTP link.

```<objPath>```以用于生产或发布的形式提供了一个文件对象的路径。该路径可以格式化为UNC、HTTP或FTP链接。

```<objProxyPath>``` provides a path to an alternate technical form of the object, most often provided at a lower resolution/bit rate/file size as compared to the ```<objPath>```.  This path can be formatted as a UNC or HTTP link.  FTP is not allowed.

```<objProxyPath>```提供了一个到对象的替代技术形式的路径，与```<objPath>```相比，通常以较低的分辨率/比特率/文件大小提供。此路径可以格式化为UNC或HTTP链接。不允许使用FTP。

```<objMetadataPath>``` provides a path that points to the xml of the metatdata of the MOS Object.  The metatdata will consist of the actual MOS Object structure and relect any updates made to the MOS Object.

提供了一个指向MOS对象元数据的xml的路径。元数据包含了实际的MOS对象结构，并反映了对MOS对象的任何更新。

These are examples of path formats:

```
1) HTTP link
a. http://server/proxy/clip392028cd2320s0e.wmv

2) FTP link
a. ftp://server/proxy/clip392028cd2320s0e.wmv

3) UNC link
a. \\server\media\clip392028cd2320s0d.mxf
```

The techDescription attribute provides a brief and very general technical description of the codec or file format.  Note that the codec name should come first, followed by additional optional description.

techDescription属性提供了编解码器或文件格式的简要和非常通用的技术描述。注意，编解码器的名称应该排在前面，后面是可选的描述。

Examples: “MPEG2 Video”, “WM9 750Kbps”, “MOS Object”

Scope of ```<objPaths>```:

The ```<objPaths>``` structure is intended to be included in both ```<mosObj>``` messages and ```<item>``` structures.

```<objPaths>```结构既包含在```<mosObj>```消息中，也包含在```<item>```结构中。

In the context of ```<item>``` structures, the ```<objPaths>``` structure is intended to be included in Stories.

在```<item>```结构的上下文中，```<objPaths>```结构旨在包含在故事中。

The ```<objPaths>``` structure should be considered to have an implied Scope of “Story” and by preference not passed to the parent MOS device in roConstruction messages from the NCS.  

```<objPaths>```结构应该被认为具有“Story”的隐含作用域，并且在来自NCS的roConstruction消息中不传递给父MOS设备。

An exception to this is if redirection is used.  In this case the ```<objPath>``` structure *is* intended to be passed to non-parent MOS devices.  The```<objPath>``` structure will enable non-parent devices to fetch the media object as a file from the parent MOS device.

例外情况是使用了重定向。在这种情况下，```<objPath>```结构旨在传递给非父设备。```<objPath>```结构将使非父设备能够从父MOS设备以文件的形式获取媒体对象。

The ```<objPath>``` structure should be passed in all roStorySend messages as part of the unmodified ```<item>``` structure within each Story.

```<objPath>```结构应该作为每个故事中未修改的```<item>```结构的一部分在所有roStorySend消息中传递。

**Example 例子**
```
<objPaths>
<objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
<objPath techDescription="MPEG2 Audio Only">\\server\media2\clip39d.mp2</objPath>
<objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clip4.wmv</objProxyPath>
<objProxyPath techDescription="WM9 64Kbps">http://server/proxy/e.wma</objProxyPath>
<objMetadataPath techDescription=”MOS Object”>http://server/proxy/clip.xml</objMetadataPath>
</objPaths>
```

**Example of the ```<objPaths>``` structure in a ```<mosObj>``` message:**
```
<mos>
	<mosID>aircache.newscenter.com</mosID>
	<ncsID>ncs.newscenter.com</ncsID>
	<messageID>34</messageID>
	<mosObj>
		<objID>M000123</objID>
		<objSlug>Hotel Fire</objSlug>
		<mosAbstract>
			<b>Hotel Fire</b>
			<em>vo</em>
      </mosAbstract>
		<objGroup>Show 7</objGroup>
		<objType>VIDEO</objType>
		<objTB>59.94<objTB>
		<objRev>1</objRev>
		<objDur>1800</objDur>
		<status>NEW</status>
		<objAir>READY</objAir>
		<objPaths>
			<objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
			<objPath techDescription="MPEG2 Audio only">\\server\media2\clip392028cd2320s0d.mp2</objPath>
			<objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clip392028cd2320s0e.wmv</objProxyPath>
			<objProxyPath techDescription="WM9 64Kbps audio only">http://server/proxy/clip392028cd2320s0e.wma</objProxyPath>
			<objMetadataPath techDescription=”MOS Object”>http://server/proxy/clip.xml</objMetadataPath>
		</objPaths>
		<createdBy>Chris</createdBy>
		<created>2009-10-31T23:39:12</created>
		<changedBy>Chris</changedBy>
		<changed>2009-10-31T23:39:12</changed>
		<description>
			<p>

            Exterior footage of 

            <em>Baley Park Hotel</em>

             on fire with natural sound. Trucks are visible for the first portion of the clip. 

            <em>CG locator at 0:04 and duration 0:05, Baley Park Hotel.</em>
			</p>
			<p>
				<tab/>

            Cuts to view of fire personnel exiting hotel lobby and cleaning up after the fire is out.

         </p>
			<p>
				<em>Clip has been doubled for pad on voice over.</em>
			</p>
		</description>
		<mosExternalMetadata>
			<mosScope>STORY</mosScope>
			<mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
			<mosPayload>
				<Owner>SHOLMES</Owner>
				<ModTime>20010308142001</ModTime>
				<mediaTime>0</mediaTime>
				<TextTime>278</TextTime>
				<ModBy>LJOHNSTON</ModBy>
				<Approved>0</Approved>
				<Creator>SHOLMES</Creator>
			</mosPayload>
		</mosExternalMetadata>
	</mosObj>
</mos>
```

**Example of the use of the ```<objPaths>``` structure in a ```<item>``` structure:**

**在```<item>```结构中使用```<objPaths>```结构的例子:**
```
<item>
	<itemID>30849</itemID>
	<objID>M000628</objID>
	<mosID>testmos</mosID>
	<objPaths>
		<objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
		<objPath techDescription="MPEG2 Audio Only">\\server\media2\clip392028cd2320s0d.mp2</objPath>
		<objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clip392028cd2320s0e.wmv</objProxyPath>
		<objProxyPath techDescription="WM9 64Kbps audio only">http://server/proxy/clip392028cd2320s0e.wma</objProxyPath>
		<objMetadataPath techDescription=”MOS Object”>http://server/proxy/clip.xml</objMetadataPath>
	</objPaths>
	<itemEdStart>0</itemEdStart>
	<itemEdDur>815</itemEdDur>
	<itemUserTimingDur>310</itemUserTimingDur>
	<macroIn>c01/l04/dve07</macroIn>
	<macroOut>r00</macroOut>
	<mosExternalMetadata>
		<mosScope>PLAYLIST</mosScope>
		<mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
		<mosPayload>
			<Owner>SHOLMES</Owner>
			<transitionMode>2</transitionMode>
			<transitionPoint>463</transitionPoint>
			<source>a</source>
			<destination>b</destination>
		</mosPayload>
	</mosExternalMetadata>
</item>	
```

# 5. MOS v2.8.4 ActiveX Control Specification ActiveX控制规范
 
This specification describes the method the NCS Host and an ActiveX Plug-In hosted inside it interact. The two main goals are:

该规范描述了NCS主机及其内部的ActiveX插件交互的方法。主要的两个目标是:

- To allow flexibility in defining the size and function of the ActiveX Plug-In 

允许灵活定义ActiveX插件的大小和功能

- To allow modification of Item References inside NCS stories 

允许修改NCS故事中的项目引用

It is assumed that any communication initiated by either application is the result of the user who is performing an action.

假定任何应用程序发起的通信都是正在执行操作的用户的结果。
  
## 5.1 Methods, Events and Data Types方法，事件和数据类型

**Methods 方法**
 
mosMsgFromHost
 
VB code to call the method might look like this:

调用该方法的VB代码可能如下所示:

```
sActiveXResponse = mosMsgFromHost(mosMsg)
```

**Events 事件**

mosMsgFromPlugIn
 
VB code for the NCS Host event handler might look like this:NCS主机事件处理程序的VB代码可能如下所示:

```
Private Sub MosActiveX_mosMsgFromPlugIn(mosMsg as String, mosResponse as String)
     ' Process mosMsg...
 
     ' Assign Response accordingly..
     mosResponse = GetROStorySend()
End Sub
```

**Data Type 数据类型**
mosMsg        (Unicode UCS-2)

## 5.2 Behavior 行为

**General**

Messages are sent from the NCS Host to the ActiveX Plug-In via the mosMsgFromHost Method or the OLE drag and drop data type mosMsg.  Responses to select messages are returned via the return value of the mosMsgFromHost method.

消息从NCS主机通过mosMsgFromHost方法或OLE拖放数据类型mosMsg发送到ActiveX插件。对选择消息的响应通过mosMsgFromHost方法的返回值返回。

Messages are sent from the ActiveX Plug-In to the NCS Host via the mosMsgFromPlugIn event or the OLE drag and drop data type mosMsg.  Responses to mosMsgFromPlugIn events are returned via the mosResponse parameter. Messages sent via OLE drag and drop receive no response.

消息通过mosMsgFromPlugIn事件或OLE拖放数据类型mosMsg从ActiveX插件发送到NCS主机。对mosMsgFromPlugIn事件的响应通过mosResponse参数返回。通过OLE拖放发送的消息没有收到响应。

Data transfer between the NCS Host and the ActiveX Plug-In have been enabled via drag and drop operations as well as non-drag and drop Methods and Events.  Thus, it should be possible for application developers to enable keyboard equivalent operations for most drag and drop operations.

NCS主机与ActiveX插件之间的数据传输已通过拖放操作以及非拖放方法和事件实现。因此，应用程序开发人员应该可以为大多数拖放操作启用键盘等效操作。

**Start Up:**

**启动：**

1. Before the ActiveX Plug-In is instantiated, the NCS Host determines whether it will be instantiated in modal or non-modal mode 

在ActiveX插件实例化之前，NCS主机将确定它是在模态模式还是非模态模式中实例化

2. The NCS Host determines what options for screen metrics are available for the control.  

NCS主机确定控件可用的屏幕度量选项。

3. The NCS Host enumerates these options, giving option “0” to the metrics within which the control will be initially instantiated.  It is recommended that the NCS Host provide enumerated options for both absolute maximum and minimum screen metrics.

NCS主机枚举这些选项，将选项“0”赋予初始化控件的度量。建议NCS主机为绝对最大和最小屏幕指标提供枚举选项。

4. If the NCS Host chooses, it can optionally place either a ```<mosObj>``` message or Item info in the ```<ncsAppInfo>``` message.  The ```<storyID>``` must be included if Item information is sent.  The ```<roID>``` can optionally be included with Item information. 

如果NCS主机选择，它可以选择在```<ncsAppInfo>```消息中放置一个```<mosObj>```消息或项目信息。如果发送项目信息，则必须包含```<storyID>```。```<roID>```可以有选择地包含在项目信息中。

5. The NCS Host chooses the mode the control will be instantiated in and includes this in the ```<ncsAppInfo>``` message.

NCS主机选择将实例化控件的模式，并将其包含在```<ncsAppInfo>```消息中。

6. The NCS Host optionally provides additional context of BROWSE, EDIT or CREATE. The semantics of these choices are: 

NCS主机可选择提供额外的浏览、编辑或创建上下文。这些选择的语义如下:

a. BROWSE - tells the control to provide the ability to look at the inventory list for the MOS, and optionally to preview specific MOS Objects;

BROWSE:告诉控件提供查看MOS物品清单的功能，并可选择预览特定的MOS物品;

b. EDIT - tells the control to provide the ability to edit a MOS item that is passed in the ncsAppInfo message;

EDIT:告诉控件提供编辑在ncsAppInfo消息中传递的MOS项的能力;

c. CREATE - tells the control to provide the ability to create a new MOS Object on the Media Object server.

CREATE:告诉控件提供在媒体对象服务器上创建新的MOS对象的能力。

7. The NCS Host identifies the local user’s name and places this in the ```<ncsAppInfo>``` message.

NCS主机识别本地用户名并将其放在```<ncsAppInfo>```消息中。

8. The NCS Host also identifies its own manufacturer name, product name, and software version in the ```<ncsAppInfo>``` message.

NCS主机还在```<ncsAppInfo>```消息中标识自己的制造商名称、产品名称和软件版本。

9. The NCS Host instantiates the control. 

NCS主机实例化控件

10. The NCS Host sends the ncsAppInfo message via the mosMsgFromHost method.

NCS主机通过mosMsgFromHost方法发送ncsAppInfo消息。

11. The ActiveX Plug-In recognizes the mode it was instantiated in and checks for optional context (BROWSE, EDIT or CREATE) and the availability of window closing functionality.

ActiveX插件识别实例化它的模式，并检查可选的上下文(浏览、编辑或创建)和窗口关闭功能的可用性。

12. The ActiveX Plug-In optionally recognizes and uses the user’s name, manufacturer name, product name and software version.

ActiveX插件可选择识别和使用用户名、厂商名称、产品名称和软件版本。

13. The ActiveX Plug-In then checks for either a mosObj structure or Item structure embedded in the ```<ncsAppInfo>``` message and, if it is present, uses this information to fetch the appropriate object from its associated database/storage.

然后ActiveX插件检查```<ncsAppInfo>```消息中嵌入的mosObj结构或项目结构，如果存在，则使用该信息从关联的数据库/存储中获取适当的对象。
Additional functionality:附加功能：

1) Story Information can be sent from the NCS Host to the ActiveX Plug-In in three different manners.

故事信息可以通过三种不同的方式从NCS主机发送到ActiveX插件。

a. Users can choose to drag and drop a Story from the NCS Host to the ActiveX Plug-In.

用户可以选择将新闻从NCS主机拖放到ActiveX插件中。

The NCS Host will form an ```<roStorySend>``` message.  

NCS主机将形成一个```<roStorySend>```消息。

If a value for roID does not exist a value of “0” will be used.

如果一个值为roID不存在，值“0”将被使用。

The ```<roStorySend>``` message will be sent via OLE drag and drop and the mosMsg data type or the mosMsgFromHost method.

```<roStorySend>```消息将通过OLE拖放和mosMsg数据类型或mosMsgFromHost方法发送。

b. An alternate method exists which allows the ActiveX Plug-In to request the NCS Host send Story information.另一种方法允许ActiveX插件请求NCS主机发送故事信息。
 
Rather than use drag and drop to send Story data from the NCS Host to the ActiveX Plug-In, the ```<ncsStoryRequest>``` message can alternately be used by the ActiveX Plug-In to request Story information from the NCS Host via the mosMsgFromPlugIn event and mosResponse returned parameter.  

除了使用拖放的方式从NCS主机向ActiveX插件发送报道数据外，ActiveX插件还可以使用```<ncsStoryRequest>```消息，通过mosMsgFromPlugIn事件和mosResponse返回参数向NCS主机请求报道信息。
 
An ```<roStorySend>``` 
message is sent from the NCS Host in the mosResponse parameter as a normal response.   

消息从NCS主机在mosResponse参数中作为正常响应发送。
 
If the NCS Host cannot logically respond to the request, then an ```<ncsAck>``` message with a status value of “ERROR” is returned to the ActiveX Plug-In instead of the ```<roStorySend>``` message. 

如果NCS主机在逻辑上不能响应请求，则返回一个status值为“ERROR”的```<ncsAck>```消息，而不是返回```<roStorySend>```消息。
 
c. Unsolicited ```<roStorySend>``` messages can also be sent from the NCS Host to the ActiveX Plug-In.  

也可以从NCS主机发送>消息给ActiveX插件。

The NCS Host can initiate the stand alone ```<roStorySend>``` message, via the mosMsgFromHost method.  

An ```<ncsAck>``` 
message is returned with a value of either “ACK” or “ERROR” through the return value of the mosMsgFromHost method.

消息通过mosMsgFromHost方法的返回值返回“ACK”或“ERROR”。

2) Item reference information can be exchanged between the NCS Host and the ActiveX Plug-In in three different manners.

NCS主机与ActiveX插件之间可以通过三种不同的方式交换项目参考信息。

a.Users can choose to drag and drop an Item reference from the ActiveX Plug-In to the NCS Host.

用户可以选择将项目引用从ActiveX插件拖放到NCS主机上。

The ActiveX Plug-In will form an ```<ncsItem>``` message, using an ```<itemID>``` value of “0” (the NCS Host will actually ignore the ```<itemID>``` value), and send this message via OLE drag and drop and the mosMsg data type.

ActiveX插件将使用```<itemID>```值“0”形成一个```<ncsItem>```消息(NCS主机实际上会忽略```<itemID>```值)，并通过OLE拖放和mosMsg数据类型发送此消息。

b. A second method exists to send Item reference information between the ActiveX Plug-In and the NCS Host.第二种方法用于在ActiveX插件和NCS主机之间发送项目引用信息。

The ```<ncsItemRequest>``` message can alternately be used to send Item information from either the NCS Host to the ActiveX Plug-In via the mosMsgFromHost Method and return value, or from the ActiveX Plug-In to the NCS Host via the mosMsgFromPlugIn event and mosResponse parameter.  

```<ncsItemRequest>```消息可以通过mosMsgFromHost方法和返回值从NCS主机向ActiveX插件发送项目信息，也可以通过mosMsgFromPlugIn事件和mosResponse参数从ActiveX插件向NCS主机发送项目信息。
 
This allows either the ActiveX Plugin or NCS Host to request the other send an Item reference.  

这允许ActiveX插件或NCS主机请求对方发送一个项目引用。

An ```<ncsItem>``` message is sent as a normal response. 

作为正常响应发送一个```<ncsItem>```消息。

If either side cannot logically respond to the request, then an ```<ncsAck>``` message with a status value of “ERROR” is returned instead of the ncsItem message. 

如果任何一方不能从逻辑上响应请求，则返回状态值为“ERROR”的```<ncsAck>```消息，而不是ncsItem消息。

c. Unsolicited ```<ncsItem>``` messages can be sent between the ActiveX Plug-In and the NCS Host.  

ActiveX插件和NCS主机之间可以主动发送```<ncsItem>```消息。

Either the ActiveX Plug-In or the NCS Host can initiate the stand alone ncsItem message, via the mosMsgFromHost method or the mosMsgFromPlugIn event.  

ActiveX插件或NCS主机都可以通过mosMsgFromHost方法或mosMsgFromPlugIn事件初始化独立的ncsItem消息。

An ```<ncsAck>``` 
message is returned with a status value of either “ACK” or “ERROR” through either the value of the mosMsgFromHost method or the mosResponse parameter of the mosMsgFromPlugIn event.

返回的消息状态值为" ACK "或" ERROR "，要么是mosMsgFromHost方法的值，要么是mosMsgFromPlugIn事件的mosResponse参数。

3) The ActiveX Plug-In may request the window in which it runs be resized to one of an enumerated list of modes provided by the NCS Host.

ActiveX插件可以请求将其运行的窗口的大小调整为NCS主机提供的模式的枚举列表之一。

The ActiveX Plug-In sends an ```<ncsReqAppInfo>``` message to the NCS Host via the mosMsgFromPlugIn event.

ActiveX插件通过mosMsgFromPlugIn事件向NCS主机发送一个```<ncsReqAppInfo>```消息。

The NCS Host responds with an ```<ncsAppInfo>``` message sent via the mosResponse return parameter of the mosMsgFromPlugIn event.

NCS主机以```<ncsAppInfo>```消息响应，该消息是通过mosMsgFromPlugIn事件的mosResponse返回参数发送的。

Alternately, the ```<ncsAppInfo>``` message received on start-up can be used if a significant delay does not exist between start up and the resize request.

另外，如果在启动和调整大小请求之间不存在明显的延迟，则可以使用启动时收到的```<ncsAppInfo>```消息。

The ```<ncsAppInfo>``` message includes an enumerated list of display metrics which it will support and from which the plug-in may choose.  Enumerated option “0” will always be the current mode.  

```<ncsAppInfo>```消息包含它将支持的显示度量的枚举列表，插件可以从中选择。枚举选项“0”将始终是当前模式。

It is recommended that the NCS Host always return options for maximum and minimum possible display metrics.

建议NCS主机始终返回最大和最小可能显示指标的选项。

The ActiveX Plug-In then chooses the new mode in which it wishes to run and sends the mode number to the NCS Host in a ncsReqAppMode message via a second mosMsgFromPlugIn event.

然后，ActiveX插件选择它希望运行的新模式，并通过第二个mosMsgFromPlugIn事件，在ncsReqAppMode消息中向NCS主机发送模式号。

The NCS Host will then respond by resizing the window and sending a final ncsAppInfo message, via the mosResponse return parameter of the mosMsgFromPlugIn event,  indicating the new current mode as enumerated option “0”.

然后，NCS主机将通过调整窗口大小并通过mosMsgFromPlugIn事件的mosResponse返回参数发送最终的ncsAppInfo消息来响应，表明新的当前模式为枚举选项" 0 "。

4) The ActiveX Plug-In may request to close the window in which it is running . ActiveX插件可以请求关闭正在运行的窗口。

The ActiveX Plug-In sends an ```<ncsReqAppClose>``` message to the NCS Host via the mosMsgFromPlugIn event. 

ActiveX插件通过mosMsgFromPlugIn事件向NCS主机发送一个```<ncsReqAppClose>```消息。

If the request is not supported by the NCS Host for the current mode, the NCS Host will take no action, except to return an ```<ncsAck>``` message with a status of ERROR.  This should be a rare event – the ActiveX should check for support of the message in the ```<ncsAppInfo>``` message.

如果NCS主机不支持当前模式下的请求，NCS主机将不采取任何行动，只返回一个状态为ERROR的```<ncsAck>```消息。这应该是一个罕见的事件——ActiveX应该检查```<ncsAppInfo>```消息中的消息是否支持。

If the request is supported by the NCS Host for the current mode, the NCS Host will close the window.  The NCS may, at its option, transfer the ActiveX control to another window or release its reference to the object.

如果NCS主机支持当前模式的请求，NCS主机将关闭窗口。NCS可以根据自己的选择，将ActiveX控件转移到另一个窗口或释放它对对象的引用。

If the NCS Host changes the mode or context of the control rather than releasing it, it will return an ```<ncsAppInfo>``` message indicating the new mode in the mosResponse parameter.

如果NCS主机改变了控件的模式或上下文，而不是释放它，它将返回一个```<ncsAppInfo>```消息，指示mosResponse参数中的新模式。

If the NCS Host releases its reference to the ActiveX control, it will return an ```<ncsAck>``` message with a status of ACK. It may release its reference to the ActiveX during the mosMsgFromPlugIn event or after returning.  The ActiveX must not allow itself to be destroyed until after the call has returned.  Depending on the compiler functionality, this may require the temporary increment of the object’s reference count until the call has completed. Failure to do so may result in an access violation when the call returns. 

如果NCS主机释放它对ActiveX控件的引用，它将返回一个< ncscack >消息，状态为ACK。它可以在mosMsgFromPlugIn事件期间或返回后释放对ActiveX的引用。在调用返回之前，ActiveX不能允许自己被销毁。根据编译器的功能，这可能需要临时增加对象的引用计数，直到调用完成。如果不这样做，在调用返回时可能会导致访问冲突。

## 5.3 ActiveX Communication messages ActiveX通信消息

**MOS Messages**

- ncsAck
- ncsReqAppInfo
- ncsAppInfo
- ncsReqAppMode
- ncsStoryRequest
- ncsItemRequest
- roStorySend
- ncsItem
- mosItemReplace
- ncsReqAppClose

### 5.3.1 ncsAck - Acknowledge message 确认消息

**Purpose 目的**

The ncsAck message allows either the NCS Host or ActiveX Plug-In to acknowledge receipt of certain messages. The status value is either “ACK” or “ERROR.” If it is “ERROR,” the statusDescription value optionally describes the problem.

ncsAck消息允许NCS主机或ActiveX插件确认收到某些消息。状态值为ACK或ERROR。如果是“ERROR”，则statusDescription值可选地描述问题。

**Response 响应**

None – this is a response to several messages.

**Structural Outline 结构概述**
```
mos
   ncsAck
   status
   statusDescription?
```

**Syntax 句法**
```
<!ELEMENT ncsAck (status, statusDescription?)>
```

**Example 例子**
```
<mos>
   <ncsAck>
      <status>ERROR</status>
   </ncsAck>
</mos>
```

### 5.3.2 ncsReqAppInfo – Request Application information and context 请求应用信息和上下文

**Purpose 目的**

The ncsReqAppInfo message allows the ActiveX Plug-In to request contextual information from the NCS Host. If the NCS Host can fulfill the request, it returns the ncsAppInfo message; otherwise, it returns ncsAck with a status of “ERROR.”

 ncsReqAppInfo消息允许ActiveX插件从NCS主机请求上下文信息。如果NCS主机能够完成请求，它将返回ncsAppInfo消息;否则，它返回状态为“ERROR”的ncsAck。

**Response 回复**

ncsAppInfo 
or

ncsAck 

**Structural Outline 结构概述**
```
mos
   ncsReqAppInfo 
```

**Syntax 句法**
```
<!ELEMENT ncsReqAppInfo ()>
```

**Example 例子**
```
<mos>
   <ncsReqAppInfo/>
</mos>
```
 
### 5.3.3 ncsAppInfo – Application information and context 应用程序信息和上下文

**Purpose 目的**

The ncsAppInfo message allows the NCS Host to send contextual information to the ActiveX Plug-In. The information includes product information about the NCS Host, the context in which the ActiveX Plug-In can be instantiated, the available screen sizes and modes for the ActiveX Plug-In window and whether the window can be closed by the ActiveX.

ncsAppInfo消息允许NCS主机向ActiveX插件发送上下文信息。这些信息包括有关NCS主机的产品信息、ActiveX插件可实例化的上下文、ActiveX插件窗口可用的屏幕大小和模式，以及ActiveX是否可以关闭该窗口。

Note:  This message has two forms.  The first uses the mosObj structure and the second uses the roID/StoryID/item structure.  These tags are listed as optional; the message can be used without context of mosObj/roID/StoryID/Item information if the purpose is to instantiate an “empty” control.

注意:此消息有两个表单。第一个使用mosObj结构，第二个使用roID/StoryID/item结构。这些标签是可选的;消息可以在没有mosObj/roID/StoryID/Item信息的情况下使用，如果目的是实例化一个“空”控件。

The following are valid values of ```<mode>```:

以下是```<mode>```的有效值：

CONTAINED – The ActiveX Plug-In window is contained in an NCS Host window.

包含- ActiveX插件窗口包含在NCS主机窗口中。

MODALDIALOG – The ActiveX Plug-In window is contained in an NCS Host modal dialog.

ActiveX插件窗口包含在NCS主机模态对话框中。

NONMODAL – The ActiveX Plug-In window is contained in an NCS Host modeless dialog.

ActiveX插件窗口包含在NCS主机非模态对话框中。

TOOLBAR – The ActiveX Plug-In window is contained in an NCS Host toolbar.

工具栏- ActiveX插件窗口包含在NCS主机工具栏中。

**Response 响应**

None if sent as a response to ncsReqAppInfo

or

ncsAck if sent as an unsolicited message

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   ncsAppInfo 
      mosObj?
         roID?
         storyID?
         item?
         roID?
         storyID?
         item?
         ncsInformation
         userID
         runContext
         software
         manufacturer
         product
         version
         mosActiveXversion
         UImetric num="x"
         startx
         starty
         endx
         endy
         mode
         canClose?
```
 
Note: The optional mosObj and item elements shown in the outline refer to the corresponding elements defined in the MOS 2.8.4 Protocol. See mosObj and item, respectively.

注:大纲中显示的可选mosObj和item元素是指MOS 2.8.4协议中定义的相应元素。分别参见mosObj和item。

**Syntax 句法**
```
<!ELEMENT ncsAppInfo (mosObj?, roID?, storyID?, item?, ncsInformation)>
<!ELEMENT ncsInformation (userID, runContext, software, Uimetric*)>
<!ELEMENT software (manufacturer, product, version)>
<!ELEMENT UIMetric (startx, starty, endx, endy, mode, canClose?)>

```

**Example – mosObj form (note: no roID, storyID, or item structure is included) mosObj表单(注:不包含roID, storyID，或项目结构)**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
	<messageID/>
   <ncsAppInfo>    
      <mosObj>
         <objID>M000123</objID>
         <objSlug>Hotel Fire</objSlug>
         <mosAbstract>
            <b>Hotel Fire</b>
            <em>vo</em>:30
         </mosAbstract>
         <objGroup>Show 7</objGroup>
         <objType>VIDEO</objType>
         <objTB>59.94<objTB>
         <objRev>1</objRev>
         <objDur>1800</objDur>
         <status>NEW</status>
         <objAir>READY</objAir>
         <createdBy>Chris</createdBy>
         <created>1998-10-31T23:39:12</created>
         <changedBy>Chris</changedBy>
         <changed>1998-10-31T23:39:12</changed>
         <description>
            <p>Exterior footage of <em>Baley Park Hotel</em>on fire with natural sound. Trucks are visible for the first portion of the clip. 
<em>CG locator at 0:04 and duration 0:05, Baley Park Hotel.</em>
            </p>
            <p>
               <tab/>Cuts to view of fire personnel exiting hotel lobby and cleaning up after the fire is out.</p>
            <p>
               <em>Clip has been doubled for pad on voice over.</em>
            </p>
         </description>
         <mosExternalMetadata>
            <mosScope>STORY</mosScope>
            <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
            <mosPayload>
               <Owner>SHOLMES</Owner>
               <ModTime>20010308142001</ModTime>
               <mediaTime>0</mediaTime>
               <TextTime>278</TextTime>
               <ModBy>LJOHNSTON</ModBy>
               <Approved>0</Approved>
               <Creator>SHOLMES</Creator>
            </mosPayload>
         </mosExternalMetadata>
      </mosObj>
      <ncsInformation>
         <userID>JOHNDOE</userID>
         <runContext>BROWSE</runContext>
         <software>
            <manufacturer>Good Software R Us</manufacturer>
            <product>story composer</product>
            <version>8.9.3</version>
         </software>
         <UImetric num="0">
            <startx>690</startx>
            <starty>230</starty>
            <endx>690</endx>
            <endy>230</endy>
            <mode>CONTAINED</mode>
            <canClose>FALSE</canClose>
         </UImetric>
         <UImetric num="1">
            <startx>810</startx>
            <starty>100</starty>
            <endx>810</endx>
            <endy>490</endy>
            <mode>CONTAINED</mode>
            <canClose>FALSE</canClose>
         </UImetric>
         <UImetric num="2">
            <startx>1000</startx>
            <starty>575</starty>
            <endx>1000</endx>
            <endy>575</endy>
            <mode>NONMODAL</mode>
            <canClose>TRUE</canClose>
         </UImetric>
         <UImetric num="3">
            <startx>200</startx>
            <starty>50</starty>
            <endx>400</endx>
            <endy>50</endy>
            <mode>TOOLBAR</mode>
            <canClose>FALSE</canClose>
         </UImetric>
         <UImetric num="4">
            <startx/>
            <starty/>
            <endx/>
            <endy/>
            <mode/>
         </UImetric>
      </ncsInformation>
   </ncsAppInfo>
</mos>
```

**Example – item form (note: no mosObj structure is included)示例-项目表单(注:不包括mosObj结构)**

```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID/>
   <ncsAppInfo>
      <roID/>
      <storyID/>
      <item>
         <itemID>2</itemID>
         <itemSlug>Cat bites dog VO</itemSlug>
         <objID>A0323H1233309873139AQz</objID>
         <mosID>aircache.newscenter.com</mosID>
         <mosAbstract>Cat Bites Dog VO :17</mosAbstract>
         <itemChannel>A</itemChannel>
         <itemEdStart>0</itemEdStart>
         <itemEdDur>510</itemEdDur>
         <itemUserTimingDur>310</itemUserTimingDur>
         <itemTrigger>MANUAL</itemTrigger>
         <macroIn>1;7;5</macroIn>
         <macroOut>2;8;4</macroOut>
         <mosExternalMetadata>
            <mosScope>STORY</mosScope>
            <mosSchema>http://ncsA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
            <mosPayload>
               <Owner>SHOLMES</Owner>
               <ModTime>20010308142001</ModTime>
               <mediaTime>0</mediaTime>
               <TextTime>278</TextTime>
               <ModBy>LJOHNSTON</ModBy>
               <Approved>0</Approved>
               <Creator>SHOLMES</Creator>
            </mosPayload>
         </mosExternalMetadata>
      </item>
      <ncsInformation>
         <userID>JOHNDOE</userID>
         <runContext>BROWSE</runContext>
         <software>
            <manufacturer>Good Software R Us</manufacturer>
            <product>story composer</product>
            <version>8.9.3</version>
         </software>
         <UImetric num="0">
            <startx>690</startx>
            <starty>230</starty>
            <endx>690</endx>
            <endy>230</endy>
            <mode>CONTAINED</mode>
            <canClose>FALSE</canClose>
         </UImetric>
         <UImetric num="1">
            <startx>810</startx>
            <starty>100</starty>
            <endx>810</endx>
            <endy>490</endy>
            <mode>CONTAINED</mode>
            <canClose>FALSE</canClose>
         </UImetric>
         <UImetric num="2">
            <startx>1000</startx>
            <starty>575</starty>
            <endx>1000</endx>
            <endy>575</endy>
            <mode>NONMODAL</mode>
            <canClose>TRUE</canClose>
         </UImetric>
         <UImetric num="3">
            <startx>200</startx>
            <starty>50</starty>
            <endx>400</endx>
            <endy>50</endy>
            <mode>TOOLBAR</mode>
            <canClose>FALSE</canClose>
         </UImetric>
         <UImetric num="4">
            <startx/>
            <starty/>
            <endx/>
            <endy/>
            <mode/>
         </UImetric>
      </ncsInformation>
   </ncsAppInfo>
</mos>
```

### 5.3.4 ncsReqAppMode – Request to run Plug-In in different size window 请求在不同大小的窗口中运行插件

**Purpose 目的**

The ncsReqAppMode message allows the ActiveX Plug-In to request the NCS Host to allow it to run in a different mode.  This mode must be chosen from an enumerated list provided by the NCS Host in the ```<ncsAppInfo>``` message. If the NCS Host can fulfill the request, it returns ```<ncsAppInfo>``` containing a list of display metrics as described in part 3 of the “Additional Functionality” section. If it cannot fulfill the request, it returns ncsAck with a status of “ERROR.”

ncsReqAppMode消息允许ActiveX插件请求NCS主机允许它以不同的模式运行。此模式必须从NCS主机在```<ncsAppInfo>```消息中提供的枚举列表中选择。如果NCS主机能够满足请求，它将返回```<ncsAppInfo>```，其中包含“附加功能”部分第3部分中描述的显示指标列表。如果它不能满足请求，则返回状态为“ERROR”的ncsAck。

**Response 响应**

ncsAppInfo

or

ncsAck 

**Structural Outline 结构概述**
```
mos
   ncsReqAppMode
   UImetric num=“x”
```

**Syntax 句法**
```
<!ELEMENT ncsReqAppMode (UImetric)>
```

**Example 例子**
```
<mos>
   <ncsReqAppMode>
      <UImetric num="1"/>
   </ncsReqAppMode>
</mos>
```

### 5.3.5 ncsStoryRequest – Request the NCS Host to send a Story 请求NCS主机发送一个故事

**Purpose 目的**

This allows the ActiveX Plug-In to request the NCS Host to send it the body of a Story.  The NCS Host must determine which Story to send and whether this message is allowed in a specific context.  If there is an error or the message is not allowed, then an ncsAck message must be sent with a status of “ERROR”.

这允许ActiveX插件请求NCS主机将故事的主体发送给它。NCS主机必须确定要发送哪个Story，以及在特定上下文中是否允许此消息。如果有错误或者消息不被允许，那么必须发送一个状态为“error”的ncsAck消息。
 
**Response 响应**

roStorySend
  or
ncsAck

**Structural Outline 结构概述**
```
mos
   ncsStoryRequest
```

**Syntax 句法**
```
<!ELEMENT ncsStoryRequest EMPTY>
```

**Example 例子**
```
<mos>
   <ncsStoryRequest/>
</mos>
```

### 5.3.6 ncsItemRequest – Request the NCS Host or ActiveX Plug-In to send an Item请求NCS主机或ActiveX插件发送项目

**Purpose 目的**

This allows either application to request the other application to send an Item.  The requested application must determine which Item to send and whether this message is allowed in a specific context.  If there is an error or the message is not allowed, then an ncsAck message must be sent with a status of “ERROR”.

这允许任何一个应用程序请求另一个应用程序发送一个Item。被请求的应用程序必须确定要发送哪个Item，以及在特定的上下文中是否允许此消息。如果有错误或者消息不被允许，那么必须发送一个状态为“error”的ncsAck消息。
 
**Response 响应**

ncsItem
  or
ncsAck
 
**Structural Outline 结构概述**

mos
ncsItemRequest
 
**Syntax 句法**
```
<!ELEMENT ncsItemRequest  ()>
```

**Example 例子**
```
<mos>
   <ncsItemRequest/>
</mos>
```
 
### 5.3.7 roStorySend – Allows the NCS Host to send a Story Body to the ActiveX Plug-In roStorySend—允许NCS主机向ActiveX插件发送故事体

**Purpose 目的**

This allows the NCS Host to send the body of a story and associated metadata to the ActiveX Plug-In.  This can be done in an unsolicited manner or as a result of.ncsStoryRequest.

这允许NCS主机将故事正文和相关元数据发送到ActiveX插件。这可以以未经请求的方式完成，也可以作为. ncsstoryrequest的结果。

**Response 响应**
None if as a response to ncsStoryRequest

or

ncsAck if sent as an unsolicited message

如果作为未经请求的消息发送，则为ncsAck

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   roStorySend
      roID
      storyID
      storySlug?
      storyNum?
      storyBody (Read1stMEMasBody)
         storyPresenter*
         storyPresenterRR*
         p*
         em*
         tab*
         pi*
         pkg*
         b*
         I*
         u*
         storyItem*
            itemID
            itemSlug?
            objID
            mosID
            mosPlugInID?
            objSlug?
            objDur
            objTb
            mosAbstract?
            objSlug?
            objDur
            objTB
            mosAbstract?
            objPaths?
               objPath*
               objProxyPath*
               objMetadataPath
            itemChannel?
            itemEdStart?
            itemEdDur?
            itemUserTimingDur?
            itemTrigger?
            macroIn?
            macroOut?
            mosExternalMetadata*
            mosExternalMetadata*
```

**Syntax 句法**
```
<!ELEMENT roStorySend (roID, storyID, storySlug?, storyNum?, storyBody, mosExternalMetadata*)>	

<!ELEMENT storyBody ((storyPresenter*, storyPresenterRR*, p*, storyItem*)*)>
<!ATTLIST storyBody CDATA #IMPLIED>
<!ELEMENT storyPresenter (#PCDATA)>
<!ELEMENT storyPresenterRR (#PCDATA)>
<!ELEMENT storyItem (itemID, itemSlug?, objID, mosID, mosPlugInID?, objSlug?, objDur, objTB, mosAbstract?,objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?,  itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)> 
<!ELEMENT p (#PCDATA | em | tab | pi | pkg | b | i | u)*>  
<!ELEMENT pi (#PCDATA |  b | i | u)*>  
<!ELEMENT pkg (#PCDATA |  b | i | u)*>  
<!ELEMENT b (#PCDATA |  i | u)*>  
<!ELEMENT i (#PCDATA |  b | u)*>  
<!ELEMENT u (#PCDATA |  b | i)*>
```

**Example 例子**
```
<mos>
   <mosID>prompt.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID/>
   <roStorySend>
      <roID>96857485</roID>
      <storyID>5983A501:0049B924:8390EF1F</storyID>
      <storySlug>Show Open</storySlug>
      <storyNum>C8</storyNum>
      <storyBody>
         <storyPresenter>Suzie</storyPresenter>
         <storyPresenterRR>10</storyPresenterRR>
         <p>
            <pi> Smile </pi>
         </p>
         <p> Good Evening, I'm Suzie Humpries </p>
         <storyPresenter>Chet </storyPresenter>
         <storyPresenterRR>12</storyPresenterRR>
         <p> - and I'm Chet Daniels, this is the 5PM news on Monday November 5th.</p>
         <p>First up today - a hotel fire downtown</p>
         <storyItem>
            <itemID>2</itemID>
            <itemSlug>Cat bites dog VO</itemSlug>
            <objID>A0323H1233309873139AQz</objID>
            <mosID>aircache.newscenter.com</mosID>
            <mosAbstract>Cat Bites Dog VO :17</mosAbstract>
            <objPaths>
               <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
               <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
               <objMetadataPath techDescription="MOS Object”>http://server/proxy/clipe.xml</objMetadataPath>
            </objPaths>
            <itemChannel>A</itemChannel>
            <itemEdStart>0</itemEdStart>
            <itemEdDur>510</itemEdDur>
            <itemUserTimingDur>400</itemUserTimingDur>
            <itemTrigger>MANUAL</itemTrigger>
            <macroIn>1;7;5</macroIn>
            <macroOut>2;8;4</macroOut>
            <mosExternalMetadata>
               <mosScope>STORY</mosScope>
               <mosSchema>http://ncsA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
               <mosPayload>
                  <Owner>SHOLMES</Owner>
                  <ModTime>20010308142001</ModTime>
                  <mediaTime>0</mediaTime>
                  <TextTime>278</TextTime>
                  <ModBy>LJOHNSTON</ModBy>
                  <Approved>0</Approved>
                  <Creator>SHOLMES</Creator>
               </mosPayload>
            </mosExternalMetadata>
         </storyItem>
         <p>...as you can see, the flames were quite high. </p>
      </storyBody>
      <mosExternalMetadata>
         <mosScope>PLAYLIST</mosScope>
         <mosSchema>http://NCSA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
         <mosPayload>
            <Owner>SHOLMES</Owner>
            <changedBy>MPalmer</changedBy>
            <length>463</length>
            <show>10 pm</show>
         </mosPayload>
      </mosExternalMetadata>
   </roStorySend>
</mos>
```
 
### 5.3.8 ncsItem – Allows either the ActiveX Plug-In or NCS Host to send an Item Reference to the other application允许ActiveX插件或NCS主机向另一个应用程序发送项目引用

**Purpose 目的**

This allows either application to send an Item reference to the other application.   The receiving application must determine how to best handle the data.

这允许任何一个应用程序向另一个应用程序发送一个Item引用。接收应用程序必须确定如何最好地处理数据。

Note:  itemID is sent as the reserved value “0” which replaced with an actual value by the NCS Host before insertion into the body of a Story. 

注意:itemID作为保留值“0”发送，在插入到故事主体之前被NCS主机替换为实际值。

**Response 响应**

none if in response to an ncsItemRequest message

如果响应ncsItemRequest消息，则无

or

ncsAck if sent as an unsolicited message

**Structural Outline 结构概述**
```
mos
   ncsItem
      item
         itemID
         itemSlug?
         objID
         mosID
         mosPlugInID?
         mosAbstract?
         objPaths?
            objPath*
            objProxyPath*
            objMetadataPath
         itemChannel?
         itemEdStart?
         itemEdDur?
         itemUserTimingDur?
         itemTrigger?
         macroIn?
         macroOut?
         mosExternalMetadata*
```

**Syntax 句法**
```
<!ELEMENT ncsItem (item)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosPlugInID?, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?,  itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
```

**Example 例子**
```
<mos>
   <ncsItem>
      <item>
         <itemID>2</itemID>
         <itemSlug>Cat bites dog VO</itemSlug>
         <objID>A0323H1233309873139AQz</objID>
         <mosID>aircache.newscenter.com</mosID>
         <mosPlugInID>Shell.Explorer.2</mosPlugInID>
         <mosAbstract>Cat Bites Dog VO :17</mosAbstract>
         <objPaths>
            <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
            <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
            <objMetadataPath techDescription="MOS Object”>http://server/proxy/clipe.xml</objMetadataPath>
         </objPaths>
         <itemChannel>A</itemChannel>
         <itemEdStart>0</itemEdStart>
         <itemEdDur>510</itemEdDur>
         <itemUserTimingDur>310</itemUserTimingDur>
         <itemTrigger>MANUAL</itemTrigger>
         <macroIn>1;7;5</macroIn>
         <macroOut>2;8;4</macroOut>
         <mosExternalMetadata>
            <mosScope>STORY</mosScope>
            <mosSchema>http://ncsA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
            <mosPayload>
               <Owner>SHOLMES</Owner>
               <ModTime>20010308142001</ModTime>
               <mediaTime>0</mediaTime>
               <TextTime>278</TextTime>
               <ModBy>LJOHNSTON</ModBy>
               <Approved>0</Approved>
               <Creator>SHOLMES</Creator>
            </mosPayload>
         </mosExternalMetadata>
      </item>
   </ncsItem>
</mos>
```

### 5.3.9 mosItemReplace – Allows the ActiveX Plug-In to replace an existing Item in a Story 允许ActiveX插件替换故事中的现有项目

**Purpose 目标**

This allows the ActiveX Plug-In to replace an IItem Reference embedded in a Story.  It is up to the NCS Host to determine which Story will be the target of this action. It is implied that the ActiveX Plug-In previously became aware of the contents of the Story through a preceding roStorySend message.

这允许ActiveX插件替换故事中嵌入的IItem引用。由NCS主机决定哪个Story将成为此操作的目标。这意味着ActiveX插件之前通过前面的roStorySend消息知道了故事的内容。

Note: The Media Object Server  to which the ActiveX Plug-In is connected should never cause an ActiveX Plug-In to initiate this message. The MOS should send the mosItemReplace message from the MOS 2.8.4 Protocol instead.

注意:ActiveX插件所连接到的媒体对象服务器不应导致ActiveX插件初始化此消息。MOS应该从MOS 2.8.4协议发送mosItemReplace消息。

Note:  itemIDs must match in order for the replace operation to take place.

注意:itemid必须匹配才能执行替换操作。

Note: This is a strict replace; the existing Item Reference is removed and the new Item Reference is inserted. This is different from the action of the mosItemReplace message sent from a MOS to a NCS, where the new Item Reference is merged into the existing Item Reference.

注意:这是一个严格的替换;现有的项目引用被移除，新的项目引用被插入。这与MOS发送到NCS的mosItemReplace消息的动作不同，在NCS中，新的项目引用将合并到现有的项目引用中。

**Response 响应**
ncsAck

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   mosItemReplace
      roID?
      storyID
      item
         itemID
         itemSlug?
         objID
         mosID
         mosPlugInID?
         mosAbstract?
         mosAbstract?
         objPaths?
            objPath*
            objProxyPath*
            objMetadataPath
         itemChannel?
         itemEdStart?
         itemEdDur?
         itemUserTimingDur?
         itemTrigger?
         macroIn?
         macroOut?
         mosExternalMetadata*
```

**Syntax 句法**
```
<!ELEMENT mosItemReplace (roID, storyID, item)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosPlugInID?, objPaths?, objSlug?, objDur, objTB, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur? , itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)> 
```

**Example 例子**
```
<mos>
   <mosID>aircache.newscenter.com</mosID>
   <ncsID>ncs.newscenter.com</ncsID>
   <messageID/>
   <mosItemReplace>
      <roID>5PM</roID>
      <storyID>HOTEL FIRE</storyID>
      <item>
         <itemID>2</itemID>
         <itemSlug>Cat bites dog VO</itemSlug>
         <objID>A0323H1233309873139AQz</objID>
         <mosID>aircache.newscenter.com</mosID>
         <mosPlugInID>Shell.Explorer.2</mosPlugInID>
         <mosAbstract>Cat Bites Dog VO :17</mosAbstract>
         <objPaths>
            <objPath techDescription="MPEG2 Video">\\server\media\clip392028cd2320s0d.mxf</objPath>
            <objProxyPath techDescription="WM9 750Kbps">http://server/proxy/clipe.wmv</objProxyPath>
            <objMetadataPath techDescription="MOS Object">http://server/proxy/clipe.xml</objMetadataPath>
         </objPaths>
         <itemChannel>A</itemChannel>
         <itemEdStart>0</itemEdStart>
         <itemEdDur>510</itemEdDur>
         <itemUserTimingDur>310</itemUserTimingDur>
         <itemTrigger>MANUAL</itemTrigger>
         <macroIn>1;7;5</macroIn>
         <macroOut>2;8;4</macroOut>
         <mosExternalMetadata>
            <mosScope>STORY</mosScope>
            <mosSchema>http://ncsA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
            <mosPayload>
               <Owner>SHOLMES</Owner>
               <ModTime>20010308142001</ModTime>
               <mediaTime>0</mediaTime>
               <TextTime>278</TextTime>
               <ModBy>LJOHNSTON</ModBy>
               <Approved>0</Approved>
               <Creator>SHOLMES</Creator>
            </mosPayload>
         </mosExternalMetadata>
      </item>
   </mosItemReplace>
</mos>
```

### 5.3.10 ncsReqAppClose – Request to close window for Plug-In 请求关闭插件窗口

**Purpose 目的**

This allows the ActiveX Plug-In to request the NCS Host to close the window in which it is hosted.  If the NCS Host can fulfill the request, it closes the window and returns ncsAppInfo (if it moves the control to another window) or ncsAck with a status of ACK (if it releases its reference to the control) as described in part 4 of the “Additional Functionality” section. If it cannot fulfill the request, it returns ncsAck with a status of “ERROR.”

这允许ActiveX插件请求NCS主机关闭托管它的窗口。如果NCS主机能够完成请求，它将关闭窗口并返回ncsAppInfo(如果它将控件移动到另一个窗口)或带有ACK状态的ncsAck(如果它释放了对控件的引用)，如“附加功能”部分的第4部分所述。如果它不能满足请求，则返回状态为“ERROR”的ncsAck。

**Response 响应**

ncsAppInfo

or

ncsAck

**Structural Outline 结构概述**
```
mos
ncsReqAppClose
```

**Syntax 句法**
```
<!ELEMENT ncsReqAppClose EMPTY>
```

**Example 示例**
```
<mos>
  <ncsReqAppClose/>
</mos>
```

### 5.3.11 – ncsReqStoryAction – ActiveX can create, edit, or replace stories on a NCS ActiveX可以在NCS上创建、编辑或替换故事

**Purpose 目的**

The ncsReqStoryAction message allows the ActiveX Plug-In to update an existing story in the NCS. It is implied that the ActiveX Plug-in became previously aware of the story through a preceding roStorySend message.  This is a request only. A NACK is a perfectly valid response and must be anticipated.

ncsReqStoryAction消息允许ActiveX插件更新NCS中现有的故事。这意味着ActiveX插件通过前面的roStorySend消息预先知道了故事。这只是一个请求。NACK是一种完全有效的响应，必须预料到。

Operation	“operation” attribute
Create a Story	“NEW” 
Modify a Story	“UPDATE”
Replace a Story	“REPLACE”

A "NEW" operation tells the NCS to create a new story in its text editor. The story is not linked to any running order.
“新”操作告诉NCS在其文本编辑器中创建一个新故事。这个故事与任何运行顺序都没有联系。

An "UPDATE" operation updates specified tags within an existing story. This may include any tag which was part of the original roStorySend message, including ```<storyBody>``` or MEM-block tags. If a blank tag is included in an UPDATE message, the tag is removed from the story.

“更新”操作更新现有报道中的指定标记。这可能包括原始roStorySend消息中的任何标签，包括```<storyBody>```或MEM-block标签。如果更新消息中包含空白标签，则从报道中删除该标签。

A "REPLACE" operation replaces the entire story, including all Item references, story body text and MEM-block data.
“替换”操作将替换整个报道，包括所有项目引用、报道正文文本和mem块数据。

**Response 响应**

ncsAck

If the specified action cannot be completed, the ```<ncsAck>``` will have a value of NACK with an explanation for the NACK in ```<statusDescription>```.

如果指定的操作不能完成，```<ncsAck>```将有一个NACK值，并在```<statusDescription>```中解释NACK。

**Structural Outline 结构概述**
```
mos
   mosID
   ncsID
   messageID
   ncsReqStoryAction  (operation = {NEW, UPDATE, REPLACE}) 
      roStorySend
         roID (set to 0 for operation=NEW)
         storyID (set to 0 for operation=NEW)
         storySlug?
         storyNum?
            storyBody (Read1stMEMasBody)?
               storyPresenter*
               storyPresenterRR*
               p*
               em*
               tab*
               pi*
               pkg*
               b*
               I*
               u*
               storyItem*
                  itemID
                  itemSlug?
                  objID
                  mosID
                  mosAbstract?
                  objPaths?
                     objPath*
                     objProxyPath*
                     objMetadataPath*
                  itemChannel?
                  itemEdStart?
                  itemEdDur?
                  itemUserTimingDur?
                  itemTrigger?
                  macroIn?
                  macroOut?
                  mosExternalMetadata*
                  mosExternalMetadata*

```

**Syntax 句法**
```
<!ELEMENT ncsReqStoryAction (roStorySend)>
<!ATTLIST ncsReqStoryAction
		operation CDATA #REQUIRED
>
<!ELEMENT roStorySend (roID, storyID, storySlug?, storyNum?, storyBody, mosExternalMetadata*)>
<!ELEMENT storyBody ((storyPresenter*, storyPresenterRR*, p*, storyItem*)*)>
<!ATTLIST storyBody Read1stMEMasBody CDATA #IMPLIED>
<!ELEMENT storyPresenter (#PCDATA)>
<!ELEMENT storyPresenterRR (#PCDATA)>
<!ELEMENT storyItem (itemID, itemSlug?, objID, mosID, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
<!ELEMENT objPaths? (objPath?, objProxyPath?, objMetadataPath)
<!ELEMENT objPath (#PCDATA)>
<!ELEMENT objProxyPath (#PCDATA)>
<!ELEMENT objMetadataPath (#PCDATA)>
<!ELEMENT p (#PCDATA | em | tab | pi | pkg | b | i | u)*>  
<!ELEMENT pi (#PCDATA |  b | i | u)*>  
<!ELEMENT pkg (#PCDATA |  b | i | u)*>  
<!ELEMENT b (#PCDATA |  i | u)*>  
<!ELEMENT i (#PCDATA |  b | u)*>  
<!ELEMENT u (#PCDATA |  b | i)*>
```

**Example - Create**
```
<mos>
   <mosID>activex.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>507891</messageID>
   <ncsReqStoryAction  operation=”NEW” leaseLock=”2” username=”jbob”>
      <roStorySend>
         <roID></roID>
         <storyID></storyID>
         <storySlug>Show Open</storySlug>
         <storyNum>C8</storyNum>
         <storyBody>
            <storyPresenter>Suzie</storyPresenter>
            <storyPresenterRR>10</storyPresenterRR>
            <p>
               <pi> Smile </pi>
            </p>
            <p> Good Evening, I'm Suzie Humpries </p>
            <storyPresenter>Chet </storyPresenter>
            <storyPresenterRR>12</storyPresenterRR>
            <p> - and I'm Chet Daniels, this is the 5PM news on Monday November 5th.</p>
            <p>First up today - a hotel fire downtown</p>
            <storyItem>
               <itemID>1</itemID>
               <itemSlug>Hotel Fire vo</itemSlug>
               <objID>M000705</objID>
               <mosID>testmos</mosID>
               <itemEdStart>0</itemEdStart>
               <itemEdDur>800</itemEdDur>
               <itemUserTimingDur>310</itemUserTimingDur>
               <macroIn>c01/l04/dve07</macroIn>
               <macroOut>r00</macroOut>
               <mosExternalMetadata>
                  <mosScope>PLAYLIST</mosScope>
                  <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
                  <mosPayload>
                     <Owner>SHOLMES</Owner>
                     <transitionMode>2</transitionMode>
                     <transitionPoint>463</transitionPoint>
                     <source>a</source>
                     <destination>b</destination>
                  </mosPayload>
               </mosExternalMetadata>
            </storyItem>
            <p>...as you can see, the flames were quite high. </p>
         </storyBody>
         <mosExternalMetadata>
            <mosScope>PLAYLIST</mosScope>
            <mosSchema>http://NCSA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
            <mosPayload>
               <Owner>SHOLMES</Owner>
               <changedBy>MPalmer</changedBy>
               <length>463</length>
               <show>10 pm</show>
            </mosPayload>
         </mosExternalMetadata>
      </roStorySend>
   </ncsReqStoryAction>
</mos>
```

**Example – Modify**
```
<mos>
   <mosID>activex.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>507891</messageID>
   <ncsReqStoryAction  operation=”UPDATE” leaseLock=”2” username=”jbob”>
      <roStorySend>
         <roID>96857485</roID>
         <storyID>5983A501:0049B924:8390EF1F</storyID>
         <storySlug>Show Open</storySlug>
         <storyNum>C8</storyNum>
         <storyBody>
            <storyPresenter>Suzie</storyPresenter>
            <storyPresenterRR>10</storyPresenterRR>
            <p>
               <pi> Smile </pi>
            </p>
            <p> Good Evening, I'm Suzie Humpries </p>
            <storyPresenter>Chet </storyPresenter>
            <storyPresenterRR>12</storyPresenterRR>
            <p> - and I'm Chet Daniels, this is the 5PM news on Monday November 6th.</p>
            <p>First, an update on the hotel fire downtown.</p>
            <storyItem>
               <itemID>1</itemID>
               <itemSlug>Hotel Fire Update vo</itemSlug>
               <objID>M000710</objID>
               <mosID>testmos</mosID>
               <itemEdStart>0</itemEdStart>
               <itemEdDur>1600</itemEdDur>
               <itemUserTimingDur>310</itemUserTimingDur>
               <macroIn>c01/l04/dve07</macroIn>
               <macroOut>r00</macroOut>
               <mosExternalMetadata>
                  <mosScope>PLAYLIST</mosScope>
                  <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
                  <mosPayload>
                     <Owner>SHOLMES</Owner>
                     <transitionMode>2</transitionMode>
                     <transitionPoint>463</transitionPoint>
                     <source>a</source>
                     <destination>b</destination>
                  </mosPayload>
               </mosExternalMetadata>
            </storyItem>
            <p>...The police are still looking for clues. </p>
         </storyBody>
         <mosExternalMetadata>
            <mosScope>PLAYLIST</mosScope>
            <mosSchema>http://NCSA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
            <mosPayload>
               <Owner>SHOLMES</Owner>
               <changedBy>MPalmer</changedBy>
               <length>463</length>
               <show>10 pm</show>
            </mosPayload>
         </mosExternalMetadata>
      </roStorySend>
   </ncsReqStoryAction >
</mos>
```

**Example – Replace**
```
<mos>
   <mosID>activex.station.com</mosID>
   <ncsID>ncs.station.com</ncsID>
   <messageID>507891</messageID>
   <ncsReqStoryAction  operation=”REPLACE” leaseLock=”2” username=”jbob”>
      <roStorySend>
         <roID>96857485</roID>
         <storyID>5983A501:0049B924:8390EF1F</storyID>
         <storySlug>Show Open</storySlug>
         <storyNum>C8</storyNum>
         <storyBody>
            <storyPresenter>Suzie</storyPresenter>
            <storyPresenterRR>10</storyPresenterRR>
            <p>
               <pi> Smile </pi>
            </p>
            <p> Good Evening, I'm Suzie Humpries </p>
            <storyPresenter>Chet </storyPresenter>
            <storyPresenterRR>12</storyPresenterRR>
            <p> - and I'm Chet Daniels, this is the 5PM news on Monday November 6th.</p>
            <p>First, an update on the hotel fire downtown.</p>
            <storyItem>
               <itemID>1</itemID>
               <itemSlug>Hotel Fire Update vo</itemSlug>
               <objID>M000710</objID>
               <mosID>testmos</mosID>
               <itemEdStart>0</itemEdStart>
               <itemEdDur>1600</itemEdDur>
               <itemUserTimingDur>310</itemUserTimingDur>
               <macroIn>c01/l04/dve07</macroIn>
               <macroOut>r00</macroOut>
               <mosExternalMetadata>
                  <mosScope>PLAYLIST</mosScope>
                  <mosSchema>http://MOSA4.com/mos/supported_schemas/MOSAXML2.08</mosSchema>
                  <mosPayload>
                     <Owner>SHOLMES</Owner>
                     <transitionMode>2</transitionMode>
                     <transitionPoint>463</transitionPoint>
                     <source>a</source>
                     <destination>b</destination>
                  </mosPayload>
               </mosExternalMetadata>
            </storyItem>
            <p>...The police are still looking for clues. </p>
         </storyBody>
         <mosExternalMetadata>
            <mosScope>PLAYLIST</mosScope>
         <mosSchema>http://NCSA4.com/mos/supported_schemas/NCSAXML2.08</mosSchema>
            <mosPayload>
               <Owner>SHOLMES</Owner>
               <changedBy>MPalmer</changedBy>
               <length>463</length>
               <show>10 pm</show>
            </mosPayload>
         </mosExternalMetadata>
      </roStorySend>
   </ncsReqStoryAction>
</mos>
```

# 6. Field Descriptions 字段描述

Many of the terminal elements are constrained in size and/or content as listed below. Character entities count as one character in size constraints. Numeric values may be provided in decimal or hexadecimal (when preceded by “0x”, or "x").  Text constants are case sensitive. 

许多终端元素在大小和/或内容上受到限制，如下所示。字符实体在大小限制中算作一个字符。数值可以以十进制或十六进制形式提供(当前面有" 0x "或"x"时)。文本常量区分大小写。

**b**
Bold face type:  Specifies that text between tags is in boldface type.

加粗字体类型:指定标签之间的文本为加粗字体。

**canClose**

Indicates whether an NCS can close the window in which it is hosting an ActiveX control when the control sends an ncsReqAppClose message. Permitted values are TRUE and FALSE.

指示当控件发送ncsReqAppClose消息时，NCS是否可以关闭其托管ActiveX控件的窗口。允许的值为TRUE和FALSE。

**changed**
```
Changed Time/Date: Time the object was last changed in the MOS. Format is YYYY-MM-DD'T'hh:mm:ss\[,ddd\]\['Z'\], e.g. 2009-04-11T14:22:07,125Z or 2009-04-11T14:22:07,125-05:00.  Parameters displayed within brackets are optional. \[,ddd\] represents fractional time in which all three digits must be present. \[‘Z’\] indicates time zone which can be expressed as an offset from UTC in hours and minutes.  Optionally, the time zone may be replaced by the character ‘Z’ to indicate UTC.

Changed Time/Date:对象在MOS中最后一次被修改的时间。格式为YYYY-MM-DD' t 'hh:mm:ss\[，ddd\]\['Z'\]，例如:2009-04-11T14:22:07,125Z或2009-04-11T14:22:07,125-05:00。括号内显示的参数为可选参数。\[，ddd\]表示三位数都必须出现的分数时间。\[' Z '\]表示时区，可以表示为UTC的小时和分钟偏移量。可选地，时区可以替换为字符' Z '来表示UTC。
```

**changedBy**
Last Changed by: Name of the person or process that last changed the object in the MOS. This can be stored in a language other than English.

最后更改人:最后更改MOS中对象的人或进程的名称。这可以用英语以外的语言存储。

**command**

roItemCtrl command: The commands READY, EXECUTE, PAUSE and STOP, as well as general indicator, SIGNAL, can be addressed at each MOS Structure level.  In other words, a single command can begin EXECUTION of an entire Running Order, of a Story containing multiple Items, or of a single Item.

roItemCtrl命令:命令READY, EXECUTE, PAUSE和STOP，以及通用指示器，SIGNAL，可以在每个MOS结构级别处理。换句话说，单个命令可以开始执行整个运行订单、包含多个项目的故事或单个项目。

**controlDefaultParams**

```
This value represents the parameters that can be passed to an ActiveX. 
```

此值表示可以传递给ActiveX的参数。

**controlFileLocation**

```
controlFileLocation is the file location for the default ActiveX control. 
```

controlFileLocation是默认ActiveX控件的文件位置。

**controlName**

This value represents the key/classid key used to load the ActiveX from the registry.

此值表示用于从注册表加载ActiveX的键/分类键。

**controlSlug**

```
Defined by MOS 128 characters max 
```

定义为MOS最多128个字符

**created**
```
Creation Time/Date: Time the object was created in the MOS. Format is YYYY-MM-DD'T'hh:mm:ss\[,ddd\]\['Z'\], e.g. 2009-04-11T14:22:07,125Z or 2009-04-11T14:22:07,125-05:00.  Parameters displayed within brackets are optional. \[,ddd\] represents fractional time in which all three digits must be present. \[‘Z’\] indicates time zone which can be expressed as an offset from UTC in hours and minutes.  Optionally, the time zone may be replaced by the character ‘Z’ to indicate UTC.

创建时间/日期:对象在MOS中创建的时间。格式为YYYY-MM-DD' t 'hh:mm:ss\[，ddd\]\['Z'\]，例如:2009-04-11T14:22:07,125Z或2009-04-11T14:22:07,125-05:00。括号内显示的参数为可选参数。\[，ddd\]表示三位数都必须出现的分数时间。\[' Z '\]表示时区，可以表示为UTC的小时和分钟偏移量。可选地，时区可以替换为字符' Z '来表示UTC。
```

**createdBy**

Created by: Name of the person or process that created the object in the MOS. This can be stored in a language other than English. 128 chars max.

创建人:在MOS中创建对象的人或进程的名称。这可以存储在英语以外的语言。最多128个字符。

**defaultActiveX**

defaultActiveX contains tags that describe the correct settings for the ActiveX control (NOTE: no two ```<defaultactivx>```elements can have the same ```<mode>```value).```</mode></defaultactivx>```

defaultacvex包含描述ActiveX控件的正确设置的标记(注意:不能有两个```<defaultactivx>```元素具有相同的```<mode>```值)。```</mode></defaultactivx>```

**Description 描述**

Object Description: Text description of the MOS object. No maximum Length is defined. This can be stored in a language other than English.

Object Description: MOS对象的文本描述。没有定义最大长度。这可以用英语以外的语言存储。

**deviceType**

deviceType is a required attribute of supportedProfiles. The required values are either “NCS” or “MOS”.

deviceType是supportedProfiles的必需属性。要求的值是“NCS”或“MOS”。

**DOM**

Date of Manufacture.
生产日期
element_source
element_source is a tag that designates the story(s) and or item(s) to be acted upon.
Element_source是一个标记，它指定要执行的故事和或多个项目。
element_target
element_target specifies where in the running order the actions are to take place.
Element_target指定动作在运行顺序中发生的位置。

**em**

Emphasized Text: markup within description and p to emphasize text.

强调文本:描述和p中的标记，用于强调文本。

**endx**

Used in MOS ActiveX messages. The maximum width in pixels that the NCS Host allows for an ActiveX Plug-In in a particular metric in ncsAppInfo. 0XFFFFFFFF max.

用于MOS ActiveX消息。NCS主机在ncsAppInfo中的特定度量中允许ActiveX插件的最大像素宽度。0 xffffffff max。

**endy**

Used in MOS ActiveX messages. The maximum height in pixels that the NCS Host allows for an ActiveX Plug-In in a particular metric in ncsAppInfo. 0XFFFFFFFF max.

用于MOS ActiveX消息。NCS主机在ncsAppInfo中的特定度量中允许ActiveX插件的最大像素高度。0 xffffffff max。

**generalSearch**

String used for simple searching in the mosReqObjList message. Logical operators are allowed. 128 chars max.

在mosReqObjList消息中用于简单搜索的字符串。允许使用逻辑运算符。最多128个字符。

**hwRev**

HW Revision: 128 chars max.

HW 修订：最大128字符

**I**

Italics:  Specifies that text between tags is in Italics.

斜体:指定标签之间的文本为斜体。

**ID**

Identification of a Machine: text. 128 chars max.

机器识别:文本。最多128个字符。

**item**

Item: Container for item information within a Running Order message.

项目:用于运行订单消息中项目信息的容器。

**itemChannel**

Item Channel: Channel requested by the NCS for MOS to playback a running order item. 128 chars max.

项目通道:NCS为MOS回放正在运行的订单项目所请求的通道。最多128个字符。

**itemEdDur**

Item Editorial Duration: in number of samples 0XFFFFFFFF max.

项目编辑时长:in number of samples 0XFFFFFFFF max。

**itemEdStart**

Editorial Start: in number of samples 0XFFFFFFFF max.

编辑开始:在样本数量0XFFFFFFFF max。

**itemID**

Item ID: Defined by NCS, UID not required. 128 chars max.

项目ID:由NCS定义，不需要UID。最多128个字符。

**itemSlug**

Item Slug: Defined by NCS. 128 chars max

Item Slug: 由NCS定义，最多128字符。

**itemTrigger**

Item Air Trigger: “MANUAL”, “TIMED” or “CHAINED”.

CHAINED (sign +/-) (value in # of samples)

CHAINED -10 would start the specified clip 10 samples before the proceeding clip ended. CHAINED 10 would start the specified clip 10 samples after the preceding clip ended, thus making a pause of 10 samples between the clips. There is a space character between the word CHAINED and the value.
空气触发:“手动”，“定时”或“链式”。
CHAINED(符号+/-)(样本数量中的值)
CHAINED -10将在继续的剪辑结束之前启动指定的剪辑10个样本。CHAINED 10将在前一个剪辑结束后启动指定的剪辑10个样本，从而在剪辑之间暂停10个样本。在单词CHAINED和值之间有一个空格字符。

**itemUserTimingDur**

Item User Timing Duration: If the NCS extracts a duration value from a MOS item for show timing, and this field has a value, then the NCS must use this value. The value is in number of samples. 0XFFFFFFFF max.

项目用户定时时长:如果NCS从MOS项目中提取了一个持续时间值用于显示定时，并且该字段有值，则NCS必须使用该值。单位为采样个数。0XFFFFFFFF max。

**leaseLock**

Interger value used in roReqStoryAction less then 999 where a MOS requests a lock on a given story from the NCS. A MOS must then send subsequent message to modify the story before the leaseLock expires.

在小于999的roReqStoryAction中使用的整数值，其中MOS请求NCS对给定故事进行锁定。然后，在leaseLock到期之前，MOS必须发送后续消息来修改故事。

**listReturnEnd**

Integer value used in mosReqObjList commands to specify the index of the last mosObj message requested or returned in a message. 0xFFFFFFFF max.

mosReqObjList命令中使用的整数值，用于指定消息中请求或返回的最后一个mosObj消息的索引。0 xffffffff max。

**listReturnStart**

Integer value used in mosReqObjList commands to specify the index of the first mosObj message requested or returned in a message. 0xFFFFFFFF max.

mosReqObjList命令中使用的整数值，用于指定消息中请求或返回的第一个mosObj消息的索引。0 xffffffff max。

**listReturnStatus**

Optional string value in the mosObjList message that specifies the reason for a zero value in the ```<listreturntotal>```tag. 128 chars max.```</listreturntotal>```

mosObjList消息中的可选字符串值，用于指定```<listreturntotal>```标记中值为零的原因。最多128个字符。```</listreturntotal>```

**listReturnTotal**

Integer value in the mosObjList message specifying how many mosObj messages are returned. 0xFFFFFFFF max.

mosObjList消息中的整数值，指定返回多少个mosObj消息。0 xffffffff max。

**mosPlugInID**

mosPlugInID is used as the unique identifier for a ActiveX control. 128 characters max.

mosPlugInID是ActiveX控件的唯一标识符。最多128个字符。

**macroIn**

Macro Transition In: Defined by MOS. 128 chars max.

宏过渡:由MOS定义。最多128个字符。

**macroOut**

Macro Transition Out: Defined by MOS. 128 chars max.

宏转换输出:由MOS定义。最多128个字符。

**manufacturer**

Used in MOS ActiveX messages. Manufacturer: Text description. 128 chars max.

用于MOS ActiveX消息。制造商:文字描述。最多128个字符。

**messageID**

Unique identifier sent with requests. See chapter 4.1.6 for a detailed description. Format: signed integer 32-bit, value above or equal to 1, decimal or hexadecimal. An empty messageID tag is allowed for messages when used in the ActiveX interface.

随请求发送的唯一标识符。详见4.1.6章。格式:32位有符号整数，值大于或等于1，十进制或十六进制。在ActiveX接口中使用消息时，允许使用空messageID标记。

**mode**

Used in MOS ActiveX messages. How the ActiveX Plug-In window appears in the NCS Host window: MODALDIALOG, MODELESS, CONTAINED, TOOLBAR.

用于MOS ActiveX消息。ActiveX插件窗口如何出现在NCS主机窗口:MODALDIALOG, MODELESS, CONTAINED, TOOLBAR。

**model**

Model: Text description. 128 chars max.

模型：文本描述，最多128字符

**modifiedBy**

Modified by: Name of the person or process that last modified the object in the MOS. This can be stored in a language other than English. 128 chars max.

修改者:最后修改MOS中对象的人员或进程的名称。这可以存储在英语以外的语言。最多128个字符。

**mosAbstract**

Abstract of the Object intended for display by the NCS.  This field may contain HTML and DHTML markup.  The specific contents are limited by the NCS vendor’s implementation.  Length is unlimited but reasonable use is suggested.

用于NCS显示的对象的摘要。该字段可能包含HTML和DHTML标记。具体内容受NCS供应商实现的限制。长度不限，但建议合理使用。

**mosActiveXversion**

Used in MOS ActiveX messages. String indicating the version of the ActiveX Plug-In. 128 chars max

用于MOS ActiveX消息。表示ActiveX插件版本的字符串。128字符

**mosID**

MOS ID: Character name for the MOS unique within a particular installation.

MOS ID:特定安装中MOS的唯一字符名称。

**mosGroup**

This field is intended to imply the name of a destination, group or folder for the Object pointer to be stored in the NCS.  128 chars max.

该字段用于暗示Object指针要存储在NCS中的目标、组或文件夹的名称。最多128个字符。

mosMsg data type

Used in MOS ActiveX messages. Clipboard format used for OLE drag and drop from the ActiveX Plug-In.

用于MOS ActiveX消息。剪贴板格式用于OLE拖放从ActiveX插件。

**mosPayload**

mosPayload is apart of the mosExternalMetadat block, and it generally includes essential metadata that is referenced within the mosSchema.

mopayload是mosExternalMetadat块的一部分，它通常包括在mosSchema中引用的基本元数据。

**mosPlugInID**

Used in MOS ActiveX messages. ID that the NCS Host can use to instantiate the ActiveX Plug-In. 128 chars max.

用于MOS ActiveX消息。NCS主机可用于实例化ActiveX插件的ID。最多128个字符。

**mosProfile**

This field is intended to define a device’s supported MOS Profiles. A “YES” or “NO” value is required for each profile.

该字段用于定义设备支持的MOS配置文件。每个配置文件都需要一个“YES”或“NO”值。

**mosRev**

MOS Revision: Text description. 128 chars max.

MOS修订:文本描述。最多128个字符。

**mosSchema**

mosSchema is the descriptive schema used within the mosPayload. The value is to be an implied pointer or URL to the actual schema document.

mosSchema是在mosPayload中使用的描述模式。该值是指向实际模式文档的隐含指针或URL。

**mosScope**

This field implies the extent to which the mosExternalMetadata block will move through the NCS workflow. Accepted values are “OBJECT” “STORY” and “PLAYLIST”

该字段表示mosExternalMetadata块将在NCS工作流中移动的程度。可接受值为" OBJECT " " STORY "和" PLAYLIST "

**ncsID**

NCS ID: Character name for the NCS unique within a particular installation. 128 chars max.

NCS ID:特定安装中NCS唯一的字符名称。最多128个字符。

**objAir**

Air Status: “READY” or “NOT READY”.

空中状态:“准备”或“未准备”。

**objDur**

Object Duration: The number of samples contained in the object. For Still Stores this would be 1. 0XFFFFFFFF MAX

对象持续时间:对象中包含的样本数量。对于Still Stores，这是1.0Xffffffff MAX

**objGroup**

Definition of the values for objGroup is left to the configuration and agreement of MOS connected equipment. The intended use is for site configuration of a limited number of locally named storage folders in the NCS or MOS.

objGroup的值定义留给MOS连接设备的配置和协议。预期用途是用于NCS或MOS中有限数量的本地命名存储文件夹的站点配置。

**objID**

Object UID: Unique ID generated by the MOS and assigned to this object. 128 chars max.

对象UID:由MOS生成并分配给该对象的唯一ID。最多128个字符。

**objPath**

This is an unambiguous path to a media file - essence.  The field length is 255 chars max, but it is suggested that the length be kept to a minimum number of characters.  These path formats are acceptable: 

UNC (eg: \\machine\\directory\\file.extension)
URL (eg: http://machine/directory/file.extension)
FTP (eg: [ftp://machine/directory/file.extension](ftp://machine/directory/file.extension))

这是一个明确的路径到一个媒体文件-精华。字段长度最大为255个字符，但建议将长度保持为最小字符数。这些路径格式是可以接受的:
UNC(例如:\\machine\\directory\\file.extension)
网址(例如:http://machine/directory/file.extension)
FTP(例如:[ftp://machine/directory/file.extension](ftp://machine/directory/file.extension))

**objProxyPath**

This is an unambiguous path to a media file – proxy. The field length is 255 chars max, but it is suggested that the length be kept to a minimum number of characters. These path formats are acceptable:
UNC (eg: \\machine\\directory\\file.extension)
URL (eg: http://machine/directory/file.extension)
(note: FTP is *NOT* allowed for objProxyPath)

这是一个媒体文件-代理的明确路径。字段长度最大为255个字符，但建议将长度保持为最小字符数。这些路径格式是可以接受的:
UNC(例如:\\machine\\directory\\file.extension)
网址(例如:http://machine/directory/file.extension)
(注意:FTP是*不允许的objProxyPath)

**objMetadataPath**

This is an unambiguous path to the xml file – MOS Object. This field length is 255 chars max, but is is suggested that the length be kept to a minimum number of characters. These path formats are acceptable:
UNC (eg: \\machine\\directory\\file.extension)
URL (eg: http://machine/directory/file.extension)
FTP (eg: [ftp://machine/directory/file.extension](ftp://machine/directory/file.extension))

这是一个明确的路径到xml文件- MOS对象。该字段的长度最大为255个字符，但建议长度保持为最小字符数。这些路径格式是可以接受的:
UNC(例如:\\machine\\directory\\file.extension)
网址(例如:http://machine/directory/file.extension)
FTP(例如:[ftp://machine/directory/file.extension](ftp://machine/directory/file.extension))

**objRev**

Object Revision Number: 999 max.

对象修订编号:999 max。

**objSlug**

Object Slug: Textual object description. 128 chars max.

对象段:文本对象描述。最多128个字符。

**objTB**

Object Time Base: Describes the sampling rate of the object in samples per second. This tag should be populated with a value greater than 0. For PAL Video this would be 50. For NTSC it would be 59.94. For audio it would reflect the audio sampling rate. Object Time Base is used by the NCS to derive duration and other timing information. 0XFFFFFFFF MAX

对象时间基准:描述对象每秒采样的采样率。这个标记应该填充一个大于0的值。对PAL Video来说是50。而NTSC则是59.94。对于音频，它将反映音频采样率。NCS使用对象时间库来导出持续时间和其他计时信息。0 xffffffff马克斯

**objType**

Object Type: Choices are “STILL”, “AUDIO”, “VIDEO”.

对象类型:选择“仍然”，“音频”，“视频”。

**opTime**

```
Operational Time: date and time of last machine start. Format is YYYY-MM-DD'T'hh:mm:ss\[,ddd\]\['Z'\], e.g. 2009-04-11T14:22:07,125Z or 2009-04-11T14:22:07,125-05:00.  Parameters displayed within brackets are optional. \[,ddd\] represents fractional time in which all three digits must be present. \[‘Z’\] indicates time zone which can be expressed as an offset from UTC in hours and minutes.  Optionally, the time zone may be replaced by the character ‘Z’ to indicate UTC.

开机时间:上次开机的日期和时间。格式为YYYY-MM-DD' t 'hh:mm:ss\[，ddd\]\['Z'\]，例如:2009-04-11T14:22:07,125Z或2009-04-11T14:22:07,125-05:00。括号内显示的参数为可选参数。\[，ddd\]表示三位数都必须出现的分数时间。\[' Z '\]表示时区，可以表示为UTC的小时和分钟偏移量。可选地，时区可以替换为字符' Z '来表示UTC。
```

**p**

Paragraph:  Standard html delimitation for a new paragraph.

段落:新段落的标准html定界。

**pause**

Item Delay: Requested delay between items in ms 0XFFFFFFFF MAX.

项目延迟:请求项目之间的延迟，单位为ms 0XFFFFFFFF MAX。

**pi**

Presenter instructions:  Instructions to the anchor or presenter that are not to be read such as "Turn to 2-shot."

主持人指示:对主播或主持人的指示，不能读，如“转到2镜头”。

**pkg**

Package:  Specifies that text is verbatim package copy as opposed to copy to be read by presenter.

包:指定文本是逐字的包副本，而不是要由演示者读取的副本。

**product**

Used in MOS ActiveX messages. String indicating the product name of the NCS Host. 128 chars max.

用于MOS ActiveX消息。表示NCS主机的产品名称的字符串。最多128个字符。

**queryID**

Unique identifier used in mosReqObjList and mosObjList to allow the MOS to do cached searching. 128 chars max.

在mosReqObjList和mosObjList中使用的唯一标识符，允许MOS进行缓存搜索。最多128个字符。

Read1stMEMasBody

```
Allows the first MEM block to substitute the story body. 
```

允许第一个MEM块替换故事体。

**ro**

The ro tag is used within the roListAll message. ro designates each individual running order within the roListAll message.

ro标记在roListAll消息中使用。ro指定roListAll消息中每个单独的运行顺序。

**roAir**

Air Ready Flag: “READY” or “NOT READY”.

空中准备标志:“准备”或“未准备”。

**roChannel**

Running Order Channel: default channel requested by the NCS for MOS to playback a running order. 128 chars max.

运行顺序通道:NCS请求MOS播放运行顺序的默认通道。最多128个字符。

**roCtrlCmd**

Running Order Control Command:  READY, EXECUTE, PAUSE and STOP, as well as general indicator, SIGNAL, can be addressed at each level.  In other words, a single command can begin EXECUTION of an entire Running Order, of a Story containing multiple Items, or of a single Item.
运行顺序控制命令:READY, EXECUTE, PAUSE和STOP，以及通用指示灯，SIGNAL，

可以在每个级别处理。换句话说，单个命令可以开始执行整个运行订单、包含多个项目的故事或单个项目。

**roCtrlTime**

```
Running Order Control Time:  roCtrlTime is an optional field which provides a mechanism to time stamp the time of message transmission, or optionally, to provide a time in the immediate future at which the MOS should execute the command.   Format is YYYY-MM-DD'T'hh:mm:ss\[,ddd\]\['Z'\], e.g. 2009-04-11T14:22:07,125Z or 2009-04-11T14:22:07,125-05:00.  Parameters displayed within brackets are optional. \[,ddd\] represents fractional time in which all three digits must be present. \[‘Z’\] indicates time zone which can be expressed as an offset from UTC in hours and minutes.  Optionally, the time zone may be replaced by the character ‘Z’ to indicate UTC.

运行顺序控制时间:roCtrlTime是一个可选字段，它提供了一种机制来对消息传输的时间进行时间戳，或者可选地提供MOS应该在不久的将来执行命令的时间。格式为YYYY-MM-DD' t 'hh:mm:ss\[，ddd\]\['Z'\]，例如:2009-04-11T14:22:07,125Z或2009-04-11T14:22:07,125-05:00。括号内显示的参数为可选参数。\[，ddd\]表示三位数都必须出现的分数时间。\[' Z '\]表示时区，可以表示为UTC的小时和分钟偏移量。可选地，时区可以替换为字符' Z '来表示UTC。
```

**roEdDur**

Running Order Editorial Duration: duration of entire running order. Format in hh:mm:ss, e.g. 00:58:25.

运行顺序编辑时长:整个运行顺序的编辑时长。格式为hh:mm:ss，例如:00:58:25。

**roEdStart**

```
Running Order Editorial Start: date and time requested by NCS for MOS to start playback of a running order. Format is YYYY-MM-DD'T'hh:mm:ss\[,ddd\]\['Z'\], e.g. 2009-04-11T14:22:07,125Z or 2009-04-11T14:22:07,125-05:00.  Parameters displayed within brackets are optional. \[,ddd\] represents fractional time in which all three digits must be present. \[‘Z’\] indicates time zone which can be expressed as an offset from UTC in hours and minutes.  Optionally, the time zone may be replaced by the character ‘Z’ to indicate UTC.

运行命令编辑开始:NCS要求MOS开始播放运行命令的日期和时间。格式为YYYY-MM-DD' t 'hh:mm:ss\[，ddd\]\['Z'\]，例如:2009-04-11T14:22:07,125Z或2009-04-11T14:22:07,125-05:00。括号内显示的参数为可选参数。\[，ddd\]表示三位数都必须出现的分数时间。\[' Z '\]表示时区，可以表示为UTC的小时和分钟偏移量。可选地，时区可以替换为字符' Z '来表示UTC。
```

**roEventTime**

Running Order Event Time: Time of the time cue sent to the parent MOS by the NCS for a specific item event.

运行顺序事件时间:NCS为特定项目事件发送给父MOS的时间提示的时间。

**roEventType**

Running Order Event Type: The type of event that is being queued in the Running order.

运行顺序事件类型:正在按运行顺序排队的事件类型。

**roID**

Running Order UID: Unique Identifier defined by NCS. 128 chars max.

运行顺序UID:由NCS定义的唯一标识符。最多128个字符。

**roSlug**

Running Order Slug: Textual Running Order description. 128 chars max.

运行顺序段:文本的运行顺序描述。最多128个字符。

**roStatus**

Running Order Status: Options are: "OK" or error description. 128 chars max.

运行订单状态:包括“OK”或错误描述。最多128个字符。

**roTrigger**

Running Order Air Trigger: “MANUAL”, “TIMED” or “CHAINED”.
CHAINED (sign +/-) (value in # of samples)
CHAINED -10 would start the specified clip 10 samples before the proceeding clip ended. CHAINED 10 would start the specified clip 10 samples after the preceding clip ended, thus making a pause of 10 samples between the clips. There is a space character between the word CHAINED and the value.slug  Textual Object ID: This is the text slug of the object and is stored in the native language. This can be stored in a language other than English. 128 chars max.

空气触发:“手动”，“定时”或“链式”。
CHAINED(符号+/-)(样本数量中的值)
CHAINED -10将在继续的剪辑结束之前启动指定的剪辑10个样本。CHAINED 10将在前一个剪辑结束后启动指定的剪辑10个样本，从而在剪辑之间暂停10个样本。在单词CHAINED和值之间有一个空格字符。slug文本对象ID:这是对象的文本段，以本地语言存储。这可以存储在英语以外的语言。最多128个字符。

**runContext**

Used in MOS ActiveX messages. Specifies the context in which the NCS Host is instantiating the ActiveX Plug-In: BROWSE, EDIT, CREATE.

用于MOS ActiveX消息。指定NCS主机实例化ActiveX插件的上下文:浏览、编辑、创建。

**searchField**

searchField contains attributes that are originally derived from the schema returned in the initial mosListSearchableSchema message.

searchField包含最初从最初的mosListSearchableSchema消息中返回的模式派生的属性。

**searchGroup**

searchGroup contains specific queries based on the values of selected mosExternalMetadata fields.

searchGroup包含基于所选mosExternalMetadata字段值的特定查询。

**SN**

Serial Number: text serial number. 128 chars max.

Serial Number:文本序列号。最多128个字符。

**startx**

Used in MOS ActiveX messages. The minimum width in pixels that the NCS Host allows for an ActiveX Plug-In in a particular metric in ncsAppInfo. 0XFFFFFFFF max.

用于MOS ActiveX消息。NCS主机在ncsAppInfo中的特定度量中允许ActiveX插件的最小像素宽度。0 xffffffff max。

**starty**

Used in MOS ActiveX messages. The minimum height in pixels that the NCS Host allows for an ActiveX Plug-In in a particular metric in ncsAppInfo. 0XFFFFFFFF max.

用于MOS ActiveX消息。NCS主机在ncsAppInfo中的特定度量中允许ActiveX插件的最小像素高度。0 xffffffff max。

**status**

Status: Options are “NEW” “UPDATED” “MOVED” “BUSY “ “DELETED”, "NCS CTRL", "MANUAL CTRL", "READY", "NOT READY", "PLAY," "STOP".

状态:选项为“新”、“更新”、“移动”、“繁忙”、“删除”、“NCS CTRL”、“手动CTRL”、“准备好”、“未准备好”、“播放”、“停止”。

**statusDescription**

Status Description: textual description of status. 128 chars max.

状态描述:对状态的文字描述。最多128个字符。

**story**

Story: Container for story information in a Running Order message.

故事:运行订单消息中故事信息的容器。

**storyBody**

Story Body: The actual text of the story within a running order.

故事正文:按运行顺序编排的故事正文。

**storyID**

Story UID: Defined by the NCS. 128 chars max.

故事UID:由NCS定义。最多128个字符。

**storyItem**

Story Item: An item imbedded into a story that can be triggered when that point in the story is reached in the teleprompter.

故事道具:嵌入到故事中的道具，当提词器显示故事中的某个点时，该道具就会被触发。

**storyNum**

Story Number:  The name or number of the Story as used in the NCS.  This is an optional field originally intended for use by prompters. 128 chars max.

故事编号:在NCS中使用的故事名称或编号。这是一个可选字段，最初用于提示器。最多128个字符。

**storyPresenter**

Story Presenter:  The anchor or presenter of a story within an running order.

故事主持人:一个连续的故事的主持人或主持人。

**storyPresenterRR**

Story Presenter Read Rate:  The read rate of the anchor or presenter of a story within a running order.

故事主持人阅读速率:在一个运行顺序中，一个故事的主播或主持人的阅读速率。

**storySlug**

Story Slug: Textual Story description. 128 chars max.

故事片段:文本故事描述。最多128个字符。

**supportedProfiles**

This field is intened to determine the device type of the device’s supported MOS Profiles.

该字段用于确定设备支持的MOS配置文件的设备类型。

**swRev**

Software Revision: (MOS) Text description. 128 chars max.

软件修订:(MOS)文本描述。最多128个字符。

**tab**

Tab: tabulation markup within description and p.

制表符:描述和p内的制表标记。

**techDescription**

techDescription is an attribute of objPath and objProxyPath. This attribute provides a brief and very general technical description fo the codec or file format (NOTE: the codec name should come first, followed by additional optional descriptions).

techDescription是objPath和objProxyPath的属性。此属性为编解码器或文件格式提供了一个简短且非常通用的技术描述(注意:编解码器名称应该放在前面，然后是其他可选的描述)。

**time**

```
Time: Time object changed status. Format is YYYY-MM-DD'T'hh:mm:ss\[,ddd\]\['Z'\], e.g. 2009-04-11T14:22:07,125Z or 2009-04-11T14:22:07,125-05:00.  Parameters displayed within brackets are optional. \[,ddd\] represents fractional time in which all three digits must be present. \[‘Z’\] indicates time zone which can be expressed as an offset from UTC in hours and minutes.  Optionally, the time zone may be replaced by the character ‘Z’ to indicate UTC.

Time:时间对象更改状态。格式为YYYY-MM-DD' t 'hh:mm:ss\[，ddd\]\['Z'\]，例如:2009-04-11T14:22:07,125Z或2009-04-11T14:22:07,125-05:00。括号内显示的参数为可选参数。\[，ddd\]表示三位数都必须出现的分数时间。\[' Z '\]表示时区，可以表示为UTC的小时和分钟偏移量。可选地，时区可以替换为字符' Z '来表示UTC。
```

**u**

Underline: Specifies that text between tags is to be underlined.

下划线:指定标记之间的文本要加下划线。

**userName**

An attribute in the mosReqObjList family of messages and the roReqStoryAction messages which identifies a username

在mosReqObjList消息家族和roReqStoryAction消息中的一个属性，用于标识用户名

**version**

Used in MOS ActiveX messages. String indicating the version of the NCS Host. 128 chars max.

用于MOS ActiveX消息。表示NCS主机版本的字符串，最多128个字符。

# 7. Recent Changes 近期的变化

## 7.1 Changes from MOS version 2.8.3 to 2.8.4

1. ncsReqStoryAction is a new method for ActiveX Plug-Ins to create, edit, or replace stories on a NCS。

ncsReqStoryAction是一个用于ActiveX插件在NCS上创建、编辑或替换故事的新方法

2. MOS 2.8.4 XSD section was added. 

增加MOS 2.8.4 XSD章节。

3. Fixed a number of typos and added hyperlinks where necessary to improve this document’s readability. 

所示。修正了一些拼写错误，并在必要时增加了超链接，以提高本文档的可读性。

4. objTB examples and explanation have been made clearer by using the specific time base codes for NTSC.  Previous versions of MOS used the objTB of 30 for NTSC time base this would result in a objTB of 60 for NTSC.  MOS 2.8.4 uses the exact time base value of 29.97 for NTSC this results in NTSC having a objTB of 59.94.

所示。通过使用NTSC的特定时基代码，objTB示例和解释更加清晰。以前的MOS版本将NTSC时基的objTB为30，这将导致NTSC的objTB为60。MOS 2.8.4对NTSC使用了精确的时基值29.97，这导致NTSC的对象tb为59.94。

5. The listMachInfo message has been modified to allow a device to define itself as a NCS or a MOS.  Additionally, the message requires the definition of supported MOS Profiles.

listMachInfo消息已被修改，以允许设备将自己定义为NCS或MOS。此外，该消息需要定义受支持的MOS概要。

6. roReqStoryAction has been modified to give the MOS the ability to MOVE story(s) and CREATE more than one story.

roReqStoryAction已被修改，以赋予MOS移动故事和创建多个故事的能力。

7. The attribute techDescription was previously defined as not being required, this has been corrected.  techDescription is a required attribute of objPath and objProxyPaths.

所示。属性techDescription以前被定义为不需要，现在已经更正了。techDescription是objPath和objproxypath的必选属性。

8. objMetadataPath has been added to the objPaths structure.  objMetadataPath is a path that resolves to the MOS object xml file.

objMetadataPath已被添加到objPaths结构中。objMetadataPath是解析到MOS对象xml文件的路径。

## 7.2 Changes from MOS version 2.8.2 to 2.8.3

1. roElementStat is a new method for the MOS to update the NCS on the status of any Item, Story, or a RO.  This allows the NCS to reflect the status of any element in the MOS Running Order in the NCS Running Order display. roElementStat now makes roStat and roItemStat legacy commands. roElementStat will be used in profile two as a means of the NCS updateing the MOS on the status of items as well as ROs.  Additionally, roElementStat will be used in profile four as a means for the NCS to update a MOS on the status of a story.

roElementStat是MOS根据任何物品、故事或RO的状态更新NCS的新方法。这允许NCS在NCS运行顺序显示中反映MOS运行顺序中任何元素的状态。roElementStat现在使roStat和roItemStat遗留命令。roElementStat将用于配置文件2，作为NCS更新MOS物品状态和ROs的一种手段。此外，roElementStat将在profile 4中作为NCS更新MOS故事状态的一种手段。

2. The roStorySend message has been modified to allow for transmission of agency/wire protocol data. This has been implemented by adding an optional attribute, Read1stMEMasBody,, to the storyBody tag that indicates an agency/wire transmission is in use. The Read1stMEMasBody tag will allow the first MEM block to substitute the story body.  Users should look for the body of the story in the first MEM block.  Examples of agency/wire data are newsML, IPC, NAA, and other custom formats.   

roStorySend消息已被修改，以允许传输代理/线路协议数据。这是通过为storyBody标签添加一个可选属性Read1stMEMasBody来实现的，该属性表示正在使用代理/有线传输。Read1stMEMasBody标签将允许第一个MEM块替换故事体。用户应该在第一个MEM块中查找故事的主体。代理/线路数据的例子有newsML、IPC、NAA和其他自定义格式。

3. An attribute has been added to the mosReqObjList family of messages and the roReqStoryAction messages which identifies a username. 

在mosReqObjList消息家族和roReqStoryAction消息中添加了一个标识用户名的属性。

## 7.3 Changes from MOS version 2.8.1 to 2.8.2

1. The roAck and roItemStat messages now contain an optional itemChannel element. Its purpose is to allow the NCS to reflect a new channel when the MOS changes the channel on an item. 

roAck和roItemStat消息现在包含一个可选的itemChannel元素。它的目的是允许NCS在MOS改变一个物品的通道时反映一个新的通道。

2. The mosObj message now contains an optional objPaths element. Its purpose is to allow the MOS to indicate how to retrieve its media objects. 

mosObj消息现在包含一个可选的objPaths元素。它的目的是让MOS指示如何检索其媒体对象。

3. A new message called mosReqObjAction has been added to.Profile 3. It is a generalization of the mosObjectCreate message, in that it allows an NCS to modify or delete the placeholder MOS objects that it creates. 

已经添加了一个名为mosReqObjAction的新消息。概要文件3。它是mosObjectCreate消息的泛化，因为它允许NCS修改或删除它创建的占位符MOS对象。

4. A new profile “Profile 7 – MOS RO/Content List Modification” has been added. Its purpose is to allow a MOS to make changes to the running order in an NCS. The profile contains one new message called roReqStoryAction. This message allows the MOS to add, modify, or delete stories in the NCS. Correspondingly, there is a new tag called mosProfile7 in the listMachInfo message. 

一个新的profile " profile 7 - MOS RO/Content List Modification "已被添加。它的目的是允许MOS对NCS的运行顺序进行更改。该描述文件包含一条名为roReqStoryAction的新消息。此消息允许MOS添加、修改或删除NCS中的故事。相应地，在listMachInfo消息中有一个名为mosProfile7的新标签。

5. The roElementAction message has a new operation “SWAP.” This repairs an oversight made in version 2.8, where the roStorySwap message was supposed to be replaced by,roElementAction, but the method was never specified. 

roElementAction消息有一个新操作“SWAP”。这修复了2.8版本中的一个疏忽，其中roStorySwap消息应该被替换为，roElementAction，但从未指定该方法。

6. The objPath element has been added as an option to mosObj and item messages and structures.  This provides an explicit and unambiguous path to the media file.  

objPath元素已经作为一个选项添加到mosObj和item消息和结构中。这为媒体文件提供了一个明确而无歧义的路径。

## 7.4 Changes from MOS version 2.8 to 2.8.1

1. A new family of messages has been added to allow the NCS to query the MOS for object metadata meeting certain criteria. The mosReqObjList message supports a subset of the XPath query language for mosObj message retrieval. They have been added to Profile 3 – Advanced Object-Based Workflow. 

增加了一个新的消息族，允许NCS向MOS查询满足某些条件的对象元数据。mosReqObjList消息支持用于mosObj消息检索的XPath查询语言的子集。它们已被添加到概要3——基于对象的高级工作流中。

2. A new messageID element has been added to all the MOS device messages to support intelligent retry if a connection times out before a response to a message has been received. Three ActiveX messages also had the messageID tag added:

在所有MOS设备消息中添加了一个新的messageID元素，支持在连接超时时在收到响应之前智能重试。还有三个ActiveX消息添加了messageID标签:

3. ncsAppInfo

4. mosItemReplace

5. oStorySend

6. The ActiveX messages do not require a value for the tag, as the communication happens within a single process. 

ActiveX消息不需要标签的值，因为通信是在单个进程中进行的。

7. Added a new ActiveX message.ncsReqAppClose. A hosted ActiveX Plugin can send this message to the NCS Host when it wants to shut itself down. 

添加了一个新的ActiveX消息。托管的ActiveX插件可以在它想要关闭自己时将此消息发送到NCS主机。

8. The roElementAction message description has been rewritten to make its use clearer. More examples have also been added. The message syntax and functionality have not changed. 

roElementAction消息描述已经重写，以使其使用更清晰。还添加了更多示例。消息语法和功能没有改变。

9. All messages are now included in the DTD. 

10. All the example messages have been validated by the DTD. 

## 7.5 Changes from MOS version 2.6 to 2.8

The following command messages have been added:

已经添加了以下命令消息：

1. A single preferred command message, roElementAction, is now available for manipulation of story and item sequences.  This command message can effectively replace all existing use of roStory and roItem commands.

现在我们可以使用roElementAction命令来操纵故事和道具序列了。该命令消息可以有效地替换所有现有的roStory和roItem命令。

2. Five additional commands were added as alternates to roElementAction to ease transition and provide backward compatibility.  These commands are allowed in MOS v2.8 but will be phased out at some point in the future

另外添加了5个命令作为roElementAction的替代，以简化过渡并提供向后兼容性。这些命令在MOS v2.8中是允许的，但将在未来的某个时候逐步取消

- roItemInsert
- roItemReplace
- roItemMoveMultiple
- roItemDelete
- roStoryMoveMultiple – allows multiple stories to be moved in a single command.

Item level commands are analogous to the story-level commands with similar names.

道具级别的命令与故事级别的命令有着相似的名称。

The item-level Append and Swap commands can be performed by using,roItemInsert and roItemMoveMultiple, respectively, and provide no extra performance gain. Hence roItemAppend and roItemSwap are not needed.

项级的追加和交换命令可以分别通过使用roItemInsert和roitemmovmultiple来执行，并且不会带来额外的性能提升。因此，不需要roItemAppend和roItemSwap。

Note: these commands are used to manage items within a single story; these cannot be used to copy or move items between stories.  

注意:这些命令用于管理单个故事中的项目;它们不能用于在故事之间复制或移动元素。

The following command messages have been changed:

以下命令消息已更改:

1. mosReqAll - command has reversed the meaning of the ```<pause>``` tag, so that a pause value greater than zero means that individual mosObj messages are sent by the MOS. A pause value of zero means that a single mosListAll message is sent by the MOS. 

mosReqAll -命令颠倒了```<pause>```标签的含义，使pause值大于0意味着单个mosObj消息由MOS发送。pause值为0表示MOS只发送一条mosListAll消息。

2. mosListAll - command now contains ```<mosObj>``` tags, instead of all the object fields appearing as direct tags inside ```<mosListAll>```.

mosListAll -命令现在包含```<mosObj>```标签，而不是所有对象字段显示为直接标签在```<mosListAll>```。

3. roListAll - command now contains ```<ro>``` tags, instead of all the ro fields appearing as direct tags inside roListAll.

roListAll -命令现在包含```<ro>```标签，而不是所有ro字段出现在roListAll中作为直接标签。

4. listMachInfo - command contains additional tags to define the MOS profiles supported by the MOS, and optional ActiveX configuration information.

listMachInfo -命令包含定义MOS支持的MOS配置文件的附加标记，以及可选的ActiveX配置信息。

## 7.6 Changes to MOS version 2.6 WD-2001-08-09

1. Removed second reference to mosExternalMetadata in roStorySend description

移除roStorySend描述中对mosExternalMetadata的第二次引用

2. DTD reworked with suggestions from Jiri Basek Aveco s.r.o (Jiri.Basek@aveco.com)

根据Jiri Basek Aveco s.r.o的建议重写了DTD (Jiri.Basek@aveco.com)

3. DTD also posted to web site at http://www.mosprotocol.com/mos2dot601.dtd

## 7.7 Changes from MOS version 2.5 to 2.6 WD-2001-06-06

1. Added message for mosItemReplace. 
2. Added message for roMetadataReplace. 
3. Added message for roStoryMove. 
4. Added structure for mosExternalMetadata.
5. mosExternalMetadata structure added to many common elements.
6. DTD was restructured to include new and changed elements.  The sequence of definitions was also changed.

## 7.8 Changes from MOS version 2.0 to 2.5 WD-2000-08-01

1. Added tag for mosObjCreate. 
2. Added tag for roStorySend. 
3. Added tag for roItemCue. 
4. Added tag for roCtrl.   
5. Clarified Definition of roList and roReq 
6. Fixed errors and syntax errors in documentation.   
7. Modified Item structure.  Description is as follows: 

**Modified Item Structure 修改项目结构**

**Purpose 目的**

Allows for identification of the parent Media Object Server when the play list is forcefully constructed on a machine other than an object’s parent Media Object Server, i.e. when a play list is constructed in a MOS Prompter.

允许识别父媒体对象服务器，当播放列表被强制构造在一台机器上，而不是一个对象的父媒体对象服务器，即当一个播放列表被构造在一个MOS提示器。

**Description 描述**

The format of the message remains the same.  The only change is the optional addition of the existing mosID tag.  The value of this tag, if appropriately used, is set to the ID of the referenced object’s parent Media Object Serve.  This change is reflected throughout all MOS messages which include the ```<item>``` structure. 

消息的格式保持不变。唯一的变化是可选地添加了现有的mosID标记。如果使用得当，这个标记的值将被设置为引用对象的父媒体对象服务的ID。这个变化反映在所有包含```<item>```结构的MOS消息中。

**Structural Outline 结构概述**
```
item
   itemID
   itemSlug
   mosID
   objID
   itemChannel
   itemEdStart
   itemEdDur 
   itemTrigger
   macroIn
   macroOut 
```

## 7.9 Changes for MOS 2.0 WD-1999-05-12

1. Restructured Running Order messages so that running orders contain “stories”, which contain “items”. 

重新构造运行订单消息，以便运行订单包含“故事”，其中包含“项目”。

2. Added optional channel assignment tag “itemChannel” following objID in item tag in Running Order messages. 

添加了可选的通道分配标签“itemChannel”，在运行订单消息的项目标签的objID之后。

3. Added story tag “story” to Running Order messages to contain storyID and Items. 

在运行的订单消息中添加故事标签“story”，以包含故事id和项目。

4. Changed the name of message types so that messages that are exclusive to the Media Object Metadata socket start with “mos” and messages exclusive to the Running Order socket start with “ro”. 

修改了消息类型的名称，媒体对象元数据套接字独占的消息以“mos”开头，运行顺序套接字独占的消息以“ro”开头。

5. Eliminated Running Order item messages. The same effect can be achieved using Running Order story messages. 

消除运行订单项消息。使用运行Order story消息也可以达到相同的效果。

6. Changed item slug tag from “slug” to “itemSlug” and added optional “storySlug” tag following story tag. 

将物品的slug标签从“slug”改为“itemSlug”，并在story标签之后添加可选的“storySlug”标签。

7. Added message “mosReqObj” to allow NCS to request MOS object information for a specific object by objID. Response is “mosObj”. 

增加了消息“mosReqObj”，允许NCS通过objID请求MOS对象信息。回应是“mosObj”。

8. Added optional tags for Running Order channel, start, duration and trigger (roChannel, roEdStart, roEdDur, roTrigger). Renamed item tags (itemChannel, itemEdStart, itemEdDur, itemTrigger). 

添加了可选的标签运行订单通道，开始，持续时间和触发器(roChannel, roEdStart, roEdDur, roTrigger)。重命名的项目标签(itemChannel, itemEdStart, itemEdDur, itemTrigger)。

9. Added message “roReqAll” for MOS to request list of all known running orders from an NCS. Response is “roListAll” message. 

增加了“roReqAll”信息，让MOS可以从NCS请求所有已知的正在运行的订单。响应是“roListAll”消息。

10. Changed "metadata" tag to "statusDescription" in mosAck and to "description" in mosObj message. 

修改了“元数据”标签为“statusDescription”在mosAck和“描述”在mosObj消息。

11. Added itemID to "roItemStat" message. 

## 7.10 Changes from MOS version 1.52 to 2.0 WD-1999-03-17 

1. Changed tags to XML format. 
2. Added root tag "mos". 
3. Removed space in tags. 
4. Change MOS ID and NCS ID to always be in the same sequence. 
5. Tags must be used in the sequence defined. 
6. Changed capitalization of tags for readability. 
7. Added optional formatting to metadata. 

# 8. MOS 2.8.4 DTD
```
<!-- MOS.DTD version 2.8.4 September 15, 2009-->
<!--Thanks to Jiri Basek Aveco s.r.o (Jiri.Basek@aveco.com) and the Octopus Team for the following list of modifications due to original DTD bugs : 
       1:  element "roStorySend" : comma added between "mosExternalMetadata*" and "storyBody"
       2:  element "roStorySend" old version : deactivated
       3:  element "item" : ending bracket added after "mosExternalMetadata*"
       4:  element "command" : "READY", "EXECUTE", "PAUSE", "STOP", "SIGNAL" are not elements but predefined strings 
       5:  element "mosObj" : "externalData" changed to "mosExternalData"
       6:  ATTLIST metadata : deactivated. ? should it be changed to ATTLIST mosExternalMetadata ?
       8:  element "mosScope" : "object, "story", "playlist" are not elements but predefined strings
       A9: element "mos" : "reqMachineInfo" changed to "reqMachInfo"
       A10:  element "storyNum" defined
       
Additional changes have been made to the formatting and sequence of the elements in order to better match the order of structures presented in the MOS Protocol document.
 
-->
<!-- MOS Message - One message type per message -->
<!ELEMENT mos ((ncsAck | ncsReqAppInfo | ncsReqAppMode | ncsStoryRequest | ncsItemRequest | ncsItem | ncsReqAppClose | (mosID, ncsID, messageID, (mosAck | mosObj | mosReqObj | mosReqAll | mosListAll | mosObjCreate | mosItemReplace | ncsAppInfo | roAck | roCreate | roReplace | roMetadataReplace | roDelete | roReq | roList | roReqAll | roListAll | roStat | roReadyToAir | roStoryAppend | roStoryInsert | roStoryReplace | roStoryMove | roStorySwap | roStoryDelete | roStoryMoveMultiple | roItemInsert | roItemReplace | roItemMoveMultiple | roItemDelete | roElementAction | roItemStat | roElementStat | roItemCue | roCtrl | roStorySend | heartbeat | reqMachInfo | listMachInfo | mosReqSearchableSchema | mosListSearchableSchema | mosReqObjList | mosObjList | mosReqObjAction | roReqStoryAction))))>
<!ELEMENT mosAck (objID, objRev, status, statusDescription)>
<!ELEMENT mosObj (objID, objSlug, mosAbstract?, objGroup?, objType, objTB, objRev, objDur, status, objAir, objPaths?, createdBy, created, changedBy, changed, description, mosExternalMetadata*)>
<!ELEMENT mosReqObj (objID)>
<!ELEMENT mosReqAll (pause)>
<!ELEMENT mosListAll (mosObj*)>
<!ELEMENT mosReqSearchableSchema EMPTY> 
<!ATTLIST mosReqSearchableSchema username CDATA #IMPLIED>
<!ELEMENT mosListSearchableSchema (mosSchema)>
<!ATTLIST mosListSearchableSchema username CDATA #IMPLIED>
<!ELEMENT mosReqObjList (queryID, listReturnStart, listReturnEnd, generalSearch, mosSchema, searchGroup*)>
<!ATTLIST mosReqObjList username CDATA #IMPLIED>
<!ELEMENT searchGroup (searchField+)>
<!ELEMENT searchField EMPTY>
<!ATTLIST searchField 
XPath CDATA #REQUIRED
sortByOrder CDATA #IMPLIED
sortType CDATA #IMPLIED
> 
<!ELEMENT mosObjList (queryID, listReturnStart, listReturnEnd, listReturnTotal, listReturnStatus?, list?)>
<!ATTLIST mosObjList username CDATA #IMPLIED>
<!ELEMENT list (mosObj+)>
<!ELEMENT generalSearch (#PCDATA)>
<!ELEMENT listReturnStart (#PCDATA)>
<!ELEMENT listReturnEnd (#PCDATA)>
<!ELEMENT listReturnTotal (#PCDATA)>
<!ELEMENT listReturnStatus (#PCDATA)>
<!ELEMENT queryID (#PCDATA)>
<!ELEMENT mosObjCreate (objSlug, objGroup?, objType, objTB, objDur?, time?, createdBy?, description?, mosExternalMetadata*)>
<!ELEMENT mosItemReplace (roID, storyID, item)>
<!ELEMENT ncsAck (status, statusDescription?)>
<!ELEMENT ncsAppInfo (mosObj?, roID?, storyID?, item?, ncsInformation)>
<!ELEMENT roAck (roID, roStatus, (storyID, itemID, objID, itemChannel?, status)*)>
<!ELEMENT roCreate (roID, roSlug, roChannel?, roEdStart?, roEdDur?, roTrigger?, macroIn?, macroOut?, mosExternalMetadata*, story*)>
<!ELEMENT roReplace (roID, roSlug, roChannel?, roEdStart?, roEdDur?, roTrigger?, macroIn?, macroOut?, mosExternalMetadata*, story*)>
<!ELEMENT roMetadataReplace (roID, roSlug, roChannel?, roEdStart?, roEdDur?, roTrigger?, macroIn?, macroOut?, mosExternalMetadata?)>
<!ELEMENT roDelete (roID)>
<!ELEMENT roReq (roID)>
<!ELEMENT roList (roID, roSlug, roChannel?, roEdStart?, roEdDur?, roTrigger?, macroIn?, macroOut?, mosExternalMetadata*, story*)>
<!ELEMENT roListAll (ro*)>
<!ELEMENT ro (roID, roSlug?, roChannel?, roEdStart?, roEdDur?, roTrigger?, mosExternalMetadata*)>
<!ELEMENT roStat (roID, status, time)>
<!ELEMENT roReadyToAir (roID, roAir)>
<!ELEMENT roStoryAppend (roID, story+)>
<!ELEMENT roStoryInsert (roID, storyID, story+)>
<!ELEMENT roStoryReplace (roID, storyID, story+)>
<!ELEMENT roStoryMove (roID, storyID, storyID)>
<!ELEMENT roStorySwap (roID, storyID, storyID)>
<!ELEMENT roStoryDelete (roID, storyID+)>
<!ELEMENT roStoryMoveMultiple (roID, storyID+ )>
<!ELEMENT roItemInsert (roID, storyID, itemID, item+)>
<!ELEMENT roItemReplace (roID, storyID, itemID, item+)>
<!ELEMENT roItemMoveMultiple (roID, storyID, itemID+ )>
<!ELEMENT roItemDelete (roID, storyID, itemID+ )>
<!ELEMENT roElementAction (roID, element_target?, element_source)>
<!ELEMENT element_target  (storyID, itemID?)>
<!ELEMENT element_source  (story+ | item+ | storyID+ | itemID+)>
<!ATTLIST roElementAction operation CDATA #REQUIRED>
<!ELEMENT mosReqObjAction (objSlug?, mosAbstract?, objGroup?, objType?, objTB?, objDur?, time?, createdBy?, changedBy?, changed?, description?, mosExternalMetadata*)>
<!ATTLIST mosReqObjAction
		operation CDATA #REQUIRED
		objID CDATA #IMPLIED
> 
<!ELEMENT roReqStoryAction (roStorySend)>
<!ATTLIST roReqStoryAction
		operation CDATA #REQUIRED
		leaseLock CDATA #IMPLIED
		username CDATA #IMPLIED
> 
<!ELEMENT ncsReqStoryAction (roStorySend)>
<!ATTLIST ncsReqStoryAction
		operation CDATA #REQUIRED
>
<!ELEMENT roStorySend (roID, storyID, storySlug?, storyNum?, storyBody, mosExternalMetadata*)>
<!ATTLIST storyBody Read1stMEMasBody CDATA #IMPLIED>
<!ELEMENT roItemStat (roID, storyID, itemID, objID, itemChannel?, status, time)>
<!ELEMENT roElementStat (roID, storyID?, itemID, objID?, itemChannel?, status, time)>
<!ATTLIST roElementStat  element CDATA  #REQUIRED>
<!ELEMENT roItemCue (mosID, roID, storyID, itemID, roEventType, roEventTime, mosExternalMetadata*)>
<!ELEMENT roCtrl (roID, storyID, itemID, command, mosExternalMetadata*)>
<!ELEMENT heartbeat (time)>
<!ELEMENT listMachInfo (manufacturer, model, hwRev, swRev, DOM, SN, ID, time, opTime?, mosRev, supportedProfiles, defaultActiveX*, mosExternalMetadata*)> 
<!ELEMENT supportedProfiles (mosProfile)>
<!ELEMENT mosProfile (#PCDATA)
<!ATTLIST   mosProfile number CDATA #REQUIRED>
<!ATTLIST   supportedProfiles deviceType CDATA #REQUIRED>
<!ELEMENT defaultActiveX (mode, controlFileLocation, controlSlug, controlName, controlDefaultParams)>
<!ELEMENT story (storyID, storySlug?, storyNum?, mosExternalMetadata*, item*)>
<!ELEMENT description (#PCDATA | p | em | tab)*>
<!ELEMENT storyBody ((storyPresenter*, storyPresenterRR*, p*, storyItem*)*)>
<!ELEMENT storyItem (itemID, itemSlug?, objID, mosID, mosAbstract?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
<!ELEMENT item (itemID, itemSlug?, objID, mosID, mosPlugInID?, mosAbstract?, objPaths?, itemChannel?, itemEdStart?, itemEdDur?, itemUserTimingDur?, itemTrigger?, macroIn?, macroOut?, mosExternalMetadata*)>
<!ELEMENT mosExternalMetadata (mosScope?, mosSchema, mosPayload)>
<!ELEMENT ncsInformation (userID, runContext, software, UImetric*)>
<!ELEMENT UImetric ((startx, starty, endx, endy, mode, canClose?)?)>
<!ATTLIST UImetric num CDATA #REQUIRED>
<!ELEMENT ncsItem (item)>
<!ELEMENT ncsReqAppMode (UImetric)>
<!ELEMENT software (manufacturer, product, version)>
<!ELEMENT b (#PCDATA | i | u)*>
<!ELEMENT i (#PCDATA | b | u)*>
<!ELEMENT p (#PCDATA | em | tab | pi | pkg | b | i | u)*>
<!ELEMENT pi (#PCDATA | b | i | u)*>
<!ELEMENT pkg (#PCDATA | b | i | u)*>
<!ELEMENT u (#PCDATA | b | i)*>
<!ELEMENT mosID (#PCDATA)>
<!ELEMENT ncsID (#PCDATA)>
<!ELEMENT canClose (#PCDATA)>
<!ELEMENT changed (#PCDATA)>
<!ELEMENT changedBy (#PCDATA)>
<!ELEMENT command (#PCDATA)>
<!-- valid values for "command" are "READY", "EXECUTE", "PAUSE", "STOP", "SIGNAL" -->
<!ELEMENT controlDefaultParams (#PCDATA)>
<!ELEMENT controlFileLocation (#PCDATA)>
<!ELEMENT controlName (#PCDATA)>
<!ELEMENT controlSlug (#PCDATA)>
<!ELEMENT created (#PCDATA)>
<!ELEMENT createdBy (#PCDATA)>
<!ELEMENT DOM (#PCDATA)>
<!ELEMENT em (#PCDATA)>
<!ELEMENT endx (#PCDATA)>
<!ELEMENT endy (#PCDATA)>
<!ELEMENT hwRev (#PCDATA)>
<!ELEMENT ID (#PCDATA)>
<!ELEMENT itemChannel (#PCDATA)>
<!ELEMENT itemEdDur (#PCDATA)>
<!ELEMENT itemEdStart (#PCDATA)>
<!ELEMENT itemID (#PCDATA)>
<!ELEMENT itemSlug (#PCDATA)>
<!ELEMENT itemTrigger (#PCDATA)>
<!ELEMENT itemUserTimingDur (#PCDATA)>
<!ELEMENT macroIn (#PCDATA)>
<!ELEMENT macroOut (#PCDATA)>
<!ELEMENT manufacturer (#PCDATA)>
<!ELEMENT mode (#PCDATA)>
<!ELEMENT model (#PCDATA)>
<!ELEMENT mosAbstract ANY>
<!ELEMENT mosPayload ANY>
<!ELEMENT mosPlugInID (#PCDATA)>
<!ELEMENT mosProfile (#PCDATA)>
<!ELEMENT mosSchema (#PCDATA)>
<!ELEMENT mosScope (#PCDATA)>
<!-- valid values for "mosScope" are "OBJECT", "STORY", "PLAYLIST" -->
<!ELEMENT mosRev (#PCDATA)>
<!ELEMENT ncsItemRequest EMPTY>
<!ELEMENT ncsReqAppClose EMPTY>
<!ELEMENT ncsReqAppInfo EMPTY>
<!ELEMENT ncsStoryRequest EMPTY>
<!ELEMENT objAir (#PCDATA)>
<!ELEMENT objDur (#PCDATA)>
<!ELEMENT objGroup (#PCDATA)>
<!ELEMENT objID (#PCDATA)>
<!ELEMENT objPaths ( objPath*, objProxyPath*, objMetadataPath)>
<!ELEMENT objPath (#PCDATA)>
<!ELEMENT objProxyPath (#PCDATA)>
<!ELEMENT objMetadataPath (#PCDATA)>
<!ATTLIST   objPath  techDescription CDATA #REQUIRED>
<!ATTLIST   objProxyPath techDescription CDATA #REQUIRED>
<!ATTLIST   objMetadataPath techDescription CDATA #REQUIRED>
<!ELEMENT objRev (#PCDATA)>
<!ELEMENT objSlug (#PCDATA)>
<!ELEMENT objTB (#PCDATA)>
<!ELEMENT objType (#PCDATA)>
<!ELEMENT opTime (#PCDATA)>
<!ELEMENT pause (#PCDATA)>
<!ELEMENT product (#PCDATA)>
<!ELEMENT messageID (#PCDATA)>
<!ELEMENT reqMachInfo EMPTY>
<!ELEMENT roAir (#PCDATA)>
<!ELEMENT roID (#PCDATA)>
<!ELEMENT roChannel (#PCDATA)>
<!ELEMENT roCtrlCmd (#PCDATA)>
<!ELEMENT roCtrlTime (#PCDATA)>
<!ELEMENT roEdDur (#PCDATA)>
<!ELEMENT roEdStart (#PCDATA)>
<!ELEMENT roEventTime (#PCDATA)>
<!ELEMENT roEventType (#PCDATA)>
<!ELEMENT roReqAll EMPTY>
<!ELEMENT roSlug (#PCDATA)>
<!ELEMENT roStatus (#PCDATA)>
<!ELEMENT roTrigger (#PCDATA)>
<!ELEMENT runContext (#PCDATA)>
<!ELEMENT SN (#PCDATA)>
<!ELEMENT startx (#PCDATA)>
<!ELEMENT starty (#PCDATA)>
<!ELEMENT status (#PCDATA)>
<!ELEMENT statusDescription (#PCDATA)>
<!ELEMENT storyID (#PCDATA)>
<!ELEMENT storyNum (#PCDATA)>
<!ELEMENT storyPresenter (#PCDATA)>
<!ELEMENT storyPresenterRR (#PCDATA)>
<!ELEMENT storySlug (#PCDATA)>
<!ELEMENT swRev (#PCDATA)>
<!ELEMENT tab (#PCDATA)>
<!ELEMENT time (#PCDATA)>
<!ELEMENT userID (#PCDATA)>
<!ELEMENT version (#PCDATA)>
<!-- Attributes -->
<!ATTLIST mos
       version CDATA #FIXED "-//MOS Group//DTD MOS 2.8.2//EN"
       changeDate CDATA #FIXED "09 April 2005"
> 
<!-- <!ATTLIST metadata xml:space (default | preserve) 'preserve'>  -->
```

# 9.  MOS 2.8.4 XSD

```
<MOS.XDS version 2.8.4 September 15, 2009>

<xsd:schema xmlns:xsd='http://www.w3.org/2001/XMLSchema'>
 <xsd:element name='mos'>
  <xsd:complexType>
   <xsd:choice>
    <xsd:element ref='ncsAck'/>
    <xsd:element ref='ncsReqAppInfo'/>
    <xsd:element ref='ncsReqAppMode'/>
    <xsd:element ref='ncsStoryRequest'/>
    <xsd:element ref='ncsItemRequest'/>
    <xsd:element ref='ncsItem'/>
    <xsd:element ref='ncsReqAppClose'/>
    <xsd:element ref=”ncsReqStoryAction”/>
    <xsd:sequence>
     <xsd:element ref='mosID'/>
     <xsd:element ref='ncsID'/>
     <xsd:element ref='messageID'/>
     <xsd:choice>
      <xsd:element ref='mosAck'/>
      <xsd:element ref='mosObj'/>
      <xsd:element ref='mosReqObj'/>
      <xsd:element ref='mosReqAll'/>
      <xsd:element ref='mosListAll'/>
      <xsd:element ref='mosObjCreate'/>
      <xsd:element ref='mosItemReplace'/>
      <xsd:element ref='ncsAppInfo'/>
      <xsd:element ref='roAck'/>
      <xsd:element ref='roCreate'/>
      <xsd:element ref='roReplace'/>
      <xsd:element ref='roMetadataReplace'/>
      <xsd:element ref='roDelete'/>
      <xsd:element ref='roReq'/>
      <xsd:element ref='roList'/>
      <xsd:element ref='roReqAll'/>
      <xsd:element ref='roListAll'/>
      <xsd:element ref='roStat'/>
      <xsd:element ref='roReadyToAir'/>
      <xsd:element ref='roStoryAppend'/>
      <xsd:element ref='roStoryInsert'/>
      <xsd:element ref='roStoryReplace'/>
      <xsd:element ref='roStoryMove'/>
      <xsd:element ref='roStorySwap'/>
      <xsd:element ref='roStoryDelete'/>
      <xsd:element ref='roStoryMoveMultiple'/>
      <xsd:element ref='roItemInsert'/>
      <xsd:element ref='roItemReplace'/>
      <xsd:element ref='roItemMoveMultiple'/>
      <xsd:element ref='roItemDelete'/>
      <xsd:element ref='roElementAction'/>
      <xsd:element ref='roItemStat'/>
      <xsd:element ref='roElementStat'/>
      <xsd:element ref='roItemCue'/>
      <xsd:element ref='roCtrl'/>
      <xsd:element ref='roStorySend'/>
      <xsd:element ref='heartbeat'/>
      <xsd:element ref='reqMachInfo'/>
      <xsd:element ref='listMachInfo'/>
      <xsd:element ref='mosReqSearchableSchema'/>
      <xsd:element ref='mosListSearchableSchema'/>
      <xsd:element ref='mosReqObjList'/>
      <xsd:element ref='mosObjList'/>
      <xsd:element ref='mosReqObjAction'/>
      <xsd:element ref='roReqStoryAction'/>
     </xsd:choice>
    </xsd:sequence>
   </xsd:choice>
   <xsd:attribute name='version' type='xsd:string' fixed='-//MOS Group//DTD MOS 2.8.2//EN'/>
   <xsd:attribute name='changeDate' type='xsd:string' fixed='09 April 2005'/>
  </xsd:complexType>
 </xsd:element>
 <xsd:element name='mosAck'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='objID'/>
    <xsd:element ref='objRev'/>
    <xsd:element ref='status'/>
    <xsd:element ref='statusDescription'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosObj'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='objID'/>
    <xsd:element ref='objSlug'/>
    <xsd:element ref='mosAbstract' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='objGroup' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='objType'/>
    <xsd:element ref='objTB'/>
    <xsd:element ref='objRev'/>
    <xsd:element ref='objDur'/>
    <xsd:element ref='status'/>
    <xsd:element ref='objAir'/>
    <xsd:element ref='objPaths' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='createdBy'/>
    <xsd:element ref='created'/>
    <xsd:element ref='changedBy'/>
    <xsd:element ref='changed'/>
    <xsd:element ref='description'/>
    <!--<xsd:element ref='\' minOccurs='0' maxOccurs='unbounded'/>-->
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosReqObj'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='objID'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosReqAll'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='pause'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosListAll'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='mosObj' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosReqSearchableSchema'>
  <xsd:complexType>
   <xsd:attribute name='username' type='xsd:string' use='optional'/>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosListSearchableSchema'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='mosSchema'/>
   </xsd:sequence>
   <xsd:attribute name='username' type='xsd:string' use='optional'/>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosReqObjList'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='queryID'/>
    <xsd:element ref='listReturnStart'/>
    <xsd:element ref='listReturnEnd'/>
    <xsd:element ref='generalSearch'/>
    <xsd:element ref='mosSchema'/>
    <xsd:element ref='searchGroup' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
   <xsd:attribute name='username' type='xsd:string' use='optional'/>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='searchGroup'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='searchField' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='searchField'>
  <xsd:complexType>
   <xsd:attribute name='XPath' type='xsd:string' use='required'/>
   <xsd:attribute name='sortByOrder' type='xsd:string' use='optional'/>
   <xsd:attribute name='sortType' type='xsd:string' use='optional'/>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosObjList'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='queryID'/>
    <xsd:element ref='listReturnStart'/>
    <xsd:element ref='listReturnEnd'/>
    <xsd:element ref='listReturnTotal'/>
    <xsd:element ref='listReturnStatus' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='list' minOccurs='0' maxOccurs='1'/>
   </xsd:sequence>
   <xsd:attribute name='username' type='xsd:string' use='optional'/>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='list'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='mosObj' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='generalSearch'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='listReturnStart'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:int">
   <!--Positive integers only-->
    <xsd:pattern value="^\d*\.{0,1}\d+$"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='listReturnEnd'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:int">
   <!--Positive integers only-->
    <xsd:pattern value="^\d*\.{0,1}\d+$"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='listReturnTotal'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:int">
   <!--Positive integers only-->
    <xsd:pattern value="^\d*\.{0,1}\d+$"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='listReturnStatus'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='queryID'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='mosObjCreate'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='objSlug'/>
    <xsd:element ref='objGroup' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='objType'/>
    <xsd:element ref='objTB'/>
    <xsd:element ref='objDur' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='time' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='createdBy' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='description' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosItemReplace'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='item'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>


 <xsd:element name='ncsAck'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='status'/>
    <xsd:element ref='statusDescription' minOccurs='0' maxOccurs='1'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='ncsAppInfo'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='mosObj' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roID' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='storyID' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='item' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='ncsInformation'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roAck'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='roStatus'/>
    <xsd:sequence minOccurs='0' maxOccurs='unbounded'>
     <xsd:element ref='storyID'/>
     <xsd:element ref='itemID'/>
     <xsd:element ref='objID'/>
     <xsd:element ref='itemChannel' minOccurs='0' maxOccurs='1'/>
     <xsd:element ref='status'/>
    </xsd:sequence>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roCreate'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='roSlug'/>
    <xsd:element ref='roChannel' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roEdStart' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roEdDur' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roTrigger' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='macroIn' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='macroOut' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
    <xsd:element ref='story' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roReplace'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='roSlug'/>
    <xsd:element ref='roChannel' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roEdStart' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roEdDur' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roTrigger' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='macroIn' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='macroOut' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
    <xsd:element ref='story' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roMetadataReplace'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='roSlug'/>
    <xsd:element ref='roChannel' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roEdStart' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roEdDur' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roTrigger' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref=’macroIn’ minOccurs=’0’ maxOccurs=’1’/>
    <xsd:element ref=’macroOut’ minOccurs=’0’ maxOccurs=’1’/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='1'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roDelete'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roReq'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roList'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='roSlug'/>
    <xsd:element ref='roChannel' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roEdStart' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roEdDur' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roTrigger' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='macroIn' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='macroOut' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
    <xsd:element ref='story' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roListAll'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='ro' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='ro'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='roSlug' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roChannel' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roEdStart' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roEdDur' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='roTrigger' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roStat'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='status'/>
    <xsd:element ref='time'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roReadyToAir'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='roAir'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roStoryAppend'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='story' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roStoryInsert'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='story' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roStoryReplace'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='story' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roStoryMove'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='storyID'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roStorySwap'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='storyID'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roStoryDelete'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roStoryMoveMultiple'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roItemInsert'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='itemID'/>
    <xsd:element ref='item' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roItemReplace'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='itemID'/>
    <xsd:element ref='item' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roItemMoveMultiple'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='itemID' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roItemDelete'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='itemID' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element> 

  <xsd:element name='roElementAction'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='element_target' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='element_source'/>
   </xsd:sequence>
   <xsd:attribute name='operation' use='required'>
	   <xsd:simpleType>
		   <xsd:restriction base="xsd:string">
			<xsd:enumeration value="INSERT"/>
			<xsd:enumeration value="REPLACE"/>
			<xsd:enumeration value="MOVE"/>
			<xsd:enumeration value="DELETE"/>
			<xsd:enumeration value="SWAP"/>
    </xsd:restriction>
	</xsd:simpleType>
	</xsd:attribute>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='element_target'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='storyID'/>
    <xsd:element ref='itemID' minOccurs='0' maxOccurs='1'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='element_source'>
  <xsd:complexType>
   <xsd:choice>
    <xsd:element ref='story' maxOccurs='unbounded'/>
    <xsd:element ref='item' maxOccurs='unbounded'/>
    <xsd:element ref='storyID' maxOccurs='unbounded'/>
    <xsd:element ref='itemID' maxOccurs='unbounded'/>
   </xsd:choice>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosReqObjAction'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='objSlug' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosAbstract' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='objGroup' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='objType' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='objTB' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='objDur' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='time' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='createdBy' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='changedBy' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='changed' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='description' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
   <xsd:attribute name='operation' type='xsd:string' use='required'/>
   <xsd:attribute name='objID' type='xsd:string' use='optional'/>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roReqStoryAction'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roStorySend'/>
   </xsd:sequence>
   <xsd:attribute name='operation' type='xsd:string' use='required'/>
   <xsd:attribute name='leaseLock' type='xsd:string' use='optional'/>
   <xsd:attribute name='username' type='xsd:string' use='optional'/>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roStorySend'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='storySlug' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='storyNum' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='storyBody'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roItemStat'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='itemID'/>
    <xsd:element ref='objID'/>
    <xsd:element ref='itemChannel' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='status'/>
    <xsd:element ref='time'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roElementStat'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemID'/>
    <xsd:element ref='objID' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemChannel' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='status'/>
    <xsd:element ref='time'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roItemCue'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='mosID'/>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='itemID'/>
    <xsd:element ref='roEventType'/>
    <xsd:element ref='roEventTime'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='roCtrl'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='roID'/>
    <xsd:element ref='storyID'/>
    <xsd:element ref='itemID'/>
    <xsd:element ref='command'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='heartbeat'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='time'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='listMachInfo'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='manufacturer'/>
    <xsd:element ref='model'/>
    <xsd:element ref='hwRev'/>
    <xsd:element ref='swRev'/>
    <xsd:element ref='DOM'/>
    <xsd:element ref='SN'/>
    <xsd:element ref='ID'/>
    <xsd:element ref='time'/>
    <xsd:element ref='opTime' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosRev'/>
    <xsd:element ref='SupportedProfiles'/>
    <xsd:element ref='defaultActiveX' minOccurs='0' maxOccurs='unbounded'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='defaultActiveX'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='mode'/>
    <xsd:element ref='controlFileLocation'/>
    <xsd:element ref='controlSlug'/>
    <xsd:element ref='controlName'/>
    <xsd:element ref='controlDefaultParams'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='story'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='storyID'/>
    <xsd:element ref='storySlug' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='storyNum' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
    <xsd:element ref='item' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='description'>
  <xsd:complexType mixed='true'>
   <xsd:choice minOccurs='0' maxOccurs='unbounded'>
    <xsd:element ref='p'/>
    <xsd:element ref='em'/>
    <xsd:element ref='tab'/>
   </xsd:choice>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='storyBody'>
  <xsd:complexType>
   <xsd:sequence minOccurs='0' maxOccurs='unbounded'>
    <!-- These elements should reside inside the p tag
	<xsd:element ref='storyPresenter' minOccurs='0' maxOccurs='unbounded'/>
    <xsd:element ref='storyPresenterRR' minOccurs='0' maxOccurs='unbounded'/>
	-->
    <xsd:element ref='p' minOccurs='0' maxOccurs='unbounded'/>
    <!-- Should reside in the p tag
	<xsd:element ref='storyItem' minOccurs='0' maxOccurs='unbounded'/>
	-->
   </xsd:sequence>
   <xsd:attribute name='Read1stMEMasBody' type='xsd:string' use='optional'/>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='storyItem'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='itemID'/>
    <xsd:element ref='itemSlug' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='objID'/>
    <xsd:element ref='mosID'/>
    <xsd:element ref='mosAbstract' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemChannel' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemEdStart' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemEdDur' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemUserTimingDur' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemTrigger' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='macroIn' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='macroOut' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='item'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='itemID'/>
    <xsd:element ref='itemSlug' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='objID'/>
    <xsd:element ref='mosID'/>
    <xsd:element ref='mosPlugInID' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosAbstract' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='objPaths' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemChannel' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemEdStart' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemEdDur' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemUserTimingDur' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='itemTrigger' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='macroIn' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='macroOut' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosExternalMetadata' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosExternalMetadata'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='mosScope' minOccurs='0' maxOccurs='1'/>
    <xsd:element ref='mosSchema'/>
    <xsd:element ref='mosPayload'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='ncsInformation'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='userID'/>
    <xsd:element ref='runContext'/>
    <xsd:element ref='software'/>
    <xsd:element ref='UImetric' minOccurs='0' maxOccurs='unbounded'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='UImetric'>
  <xsd:complexType>
   <xsd:sequence minOccurs='0' maxOccurs='1'>
    <xsd:element ref='startx'/>
    <xsd:element ref='starty'/>
    <xsd:element ref='endx'/>
    <xsd:element ref='endy'/>
    <xsd:element ref='mode'/>
    <xsd:element ref='canClose' minOccurs='0' maxOccurs='1'/>
   </xsd:sequence>
   <xsd:attribute name='num' type='xsd:string' use='required'/>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='ncsItem'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='item'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>
  
  <xsd:element name='ncsReqStoryAction'>
    <xsd:complexType>
      <xsd:sequence>
        <xsd:element ref='roStorySend'/>
      </xsd:sequence>
      <xsd:attribute name='operation' use='required'>
        <xsd:simpleType>
          <xsd:restriction base="xsd:string">
            <xsd:enumeration value="NEW"/>
            <xsd:enumeration value="UPDATE"/>
            <xsd:enumeration value="REPLACE"/>
          </xsd:restriction>
        </xsd:simpleType>
      </xsd:attribute>
    </xsd:complexType>
  </xsd:element>
  
 <xsd:element name='ncsReqAppMode'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='UImetric'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='software'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='manufacturer'/>
    <xsd:element ref='product'/>
    <xsd:element ref='version'/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='b'>
  <xsd:complexType mixed='true'>
   <xsd:choice minOccurs='0' maxOccurs='unbounded'>
    <xsd:element ref='i'/>
    <xsd:element ref='u'/>
   </xsd:choice>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='i'>
  <xsd:complexType mixed='true'>
   <xsd:choice minOccurs='0' maxOccurs='unbounded'>
    <xsd:element ref='b'/>
    <xsd:element ref='u'/>
   </xsd:choice>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='p'>
  <xsd:complexType mixed='true'>
   <xsd:choice minOccurs='0' maxOccurs='unbounded'>
    <xsd:element ref='em'/>
    <xsd:element ref='tab'/>
    <xsd:element ref='pi'/>
    <xsd:element ref='pkg'/>
    <xsd:element ref='b'/>
    <xsd:element ref='i'/>
    <xsd:element ref='u'/>
    <xsd:element ref='storyItem'/>
    <xsd:element ref='storyPresenter'/>
    <xsd:element ref='storyPresenterRR'/>
   </xsd:choice>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='pi'>
  <xsd:complexType mixed='true'>
   <xsd:choice minOccurs='0' maxOccurs='unbounded'>
    <xsd:element ref='b'/>
    <xsd:element ref='i'/>
    <xsd:element ref='u'/>
   </xsd:choice>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='pkg'>
  <xsd:complexType mixed='true'>
   <xsd:choice minOccurs='0' maxOccurs='unbounded'>
    <xsd:element ref='b'/>
    <xsd:element ref='i'/>
    <xsd:element ref='u'/>
   </xsd:choice>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='u'>
  <xsd:complexType mixed='true'>
   <xsd:choice minOccurs='0' maxOccurs='unbounded'>
    <xsd:element ref='b'/>
    <xsd:element ref='i'/>
   </xsd:choice>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosID'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='ncsID'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='canClose' type='xsd:boolean'>
 </xsd:element>

 <xsd:element name='changed' type='xsd:string'>
</xsd:element>

 <xsd:element name='changedBy'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='command' type='xsd:string'>
 </xsd:element>

 <xsd:element name='controlDefaultParams' type='xsd:string'>
 </xsd:element>

 <xsd:element name='controlFileLocation' type='xsd:string'>
 </xsd:element>

 <xsd:element name='controlName'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='controlSlug'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='created' type='xsd:string'>
</xsd:element>

 <xsd:element name='createdBy'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='DOM' type='xsd:string'>
 </xsd:element>

 <xsd:element name='em' type='xsd:string'>
 </xsd:element>
 <xsd:element name='endx' type='xsd:string'>
 </xsd:element>

 <xsd:element name='endy' type='xsd:string'>
 </xsd:element>

 <xsd:element name='hwRev'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='ID'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='itemChannel' type='xsd:string'>
 </xsd:element>

 <xsd:element name='itemEdDur'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:int">
   <!--Positive integers only-->
    <xsd:pattern value="^\d*\.{0,1}\d+$"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='itemEdStart'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:int">
   <!--Positive integers only-->
    <xsd:pattern value="^\d*\.{0,1}\d+$"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='itemID'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='itemSlug'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='itemTrigger' type='xsd:string'>
 </xsd:element>

 <xsd:element name='itemUserTimingDur'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:int">
   <!--Positive integers only-->
    <xsd:pattern value="^\d*\.{0,1}\d+$"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='macroIn'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='macroOut'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='manufacturer'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='mode'>
 	<xsd:simpleType>
		<xsd:restriction base="xsd:string">
			<xsd:enumeration value="MODALDIALOG"/>
			<xsd:enumeration value="MODELESS"/>
			<xsd:enumeration value="CONTAINED"/>
			<xsd:enumeration value="TOOLBAR"/>
		</xsd:restriction>
	</xsd:simpleType>
 </xsd:element>

 <xsd:element name='model'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='mosAbstract'>
  <xsd:complexType>
   <xsd:sequence>
   <xsd:any namespace="##any" processContents="skip"/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='mosPayload'>
   <!-- Does not match the examples provided on the mosProtocol web site nor doe it match what ENPS sends-->
  <xsd:complexType>
   <xsd:sequence>
   <xsd:any namespace="##any" processContents="skip"/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element> 

 <xsd:element name='mosPlugInID' type='xsd:string'>
 </xsd:element>
  <xsd:element name='SupportedProfiles'>
    <xsd:complexType>
      <xsd:sequence>
        <xsd:element ref='mosProfile' minOccurs='1' maxOccurs='8'/>
      </xsd:sequence>
      <xsd:attribute name='deviceType' use='required'>
        <xsd:simpleType>
          <xsd:restriction base="xsd:string">
            <xsd:enumeration value="MOS"/>
            <xsd:enumeration value="NCS"/>
          </xsd:restriction>
        </xsd:simpleType>
      </xsd:attribute>
    </xsd:complexType>
  </xsd:element>
  
  <xsd:element name='mosProfile' >
    <xsd:complexType>
    <xsd:simpleContent>
      <xsd:extension base='xsd:boolean'>
        <xsd:attribute name='number' use='required'>
          <xsd:simpleType>
            <xsd:restriction base="xsd:int">
              <xsd:enumeration value="0"/>
              <xsd:enumeration value="1"/>
              <xsd:enumeration value="2"/>
              <xsd:enumeration value="3"/>
              <xsd:enumeration value="4"/>
              <xsd:enumeration value="5"/>
              <xsd:enumeration value="6"/>
              <xsd:enumeration value="7"/>
            </xsd:restriction>
          </xsd:simpleType>
        </xsd:attribute>
      </xsd:extension>
    </xsd:simpleContent>
    </xsd:complexType> 
  </xsd:element>

 <xsd:element name='mosSchema' type='xsd:string'>
 </xsd:element>

 <xsd:element name='mosScope'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:enumeration value="OBJECT"/>
    <xsd:enumeration value="STORY"/>
    <xsd:enumeration value="PLAYLIST"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='mosRev'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>


 <xsd:element name='ncsItemRequest'>
  <xsd:complexType/>
 </xsd:element>

 <xsd:element name='ncsReqAppClose'>
  <xsd:complexType/>
 </xsd:element>

 <xsd:element name='ncsReqAppInfo'>
  <xsd:complexType/>
 </xsd:element>

 <xsd:element name='ncsStoryRequest'>
  <xsd:complexType/>
 </xsd:element>

 <xsd:element name='objAir'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:enumeration value="READY"/>
    <xsd:enumeration value="NOTREADY"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='objDur'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:int">
   <!--Positive integers only-->
    <xsd:pattern value="^\d*\.{0,1}\d+$"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='objGroup'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='objID'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='objPaths'>
  <xsd:complexType>
   <xsd:sequence>
    <xsd:element ref='objPath' minOccurs='0' maxOccurs='unbounded'/>
    <xsd:element ref='objProxyPath' minOccurs='0' maxOccurs='unbounded'/>
    <xsd:element ref=’objMetadataPath’ minOccurs=’0’ maxOccurs=’unbounded’/>
   </xsd:sequence>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='objPath'>
  <xsd:complexType>
  <xsd:simpleContent>
  <xsd:extension base='xsd:string'>
   <xsd:attribute name='techDescription' type='xsd:string' use='required'/>
   </xsd:extension>
   </xsd:simpleContent>
  </xsd:complexType>
 </xsd:element>

 <xsd:element name='objProxyPath'>
  <xsd:complexType>
  <xsd:simpleContent>
  <xsd:extension base='xsd:string'>
   <xsd:attribute name='techDescription' type='xsd:string' use='required'/>
   </xsd:extension>
   </xsd:simpleContent>
  </xsd:complexType>
 </xsd:element>

<xsd:element name='objMetadataPath'>
  <xsd:complexType>
  <xsd:simpleContent>
  <xsd:extension base='xsd:string'>
   <xsd:attribute name='techDescription' type='xsd:string' use='required'/>
   </xsd:extension>
   </xsd:simpleContent>
  </xsd:complexType>
 </xsd:element>


 <xsd:element name='objRev'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:int">
   <!--Positive integers up to 999 only-->
    <xsd:pattern value="\d{3}$"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='objSlug'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='objTB'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:int">
   <!--Positive integers only-->
    <xsd:pattern value="^\d*\.{0,1}\d+$"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='objType'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:enumeration value="STILL"/>
    <xsd:enumeration value="AUDIO"/>
	<xsd:enumeration value="VIDEO"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='opTime'  type='xsd:string'>
 </xsd:element>

 <xsd:element name='pause'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:int">
   <!--Positive integers only-->
    <xsd:pattern value="^\d*\.{0,1}\d+$"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='product' type='xsd:string'>
 </xsd:element>

 <xsd:element name='messageID'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:int">
   <!--Whole numbers start with 1, cannot start at 0 -->
    <xsd:pattern value="^[-+]?[1-9]\d*\.?[0]*$"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='reqMachInfo'>
  <xsd:complexType/>
 </xsd:element>

 <xsd:element name='roAir'>
  <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:enumeration value="READY"/>
	<xsd:enumeration value="NOTREADY"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='roID'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='roChannel'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='roCtrlCmd'>
  <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:enumeration value="READY"/>
	<xsd:enumeration value="EXECUTE"/>
	<xsd:enumeration value="PAUSE"/>
	<xsd:enumeration value="STOP"/>
	<xsd:enumeration value="SIGNAL"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

<xsd:element  name='roCtrlTime' type='xsd:string'>
</xsd:element>

 <xsd:element name='roEdDur'  type='xsd:string'>
 </xsd:element>

 <xsd:element name='roEdStart' type='xsd:string'>
</xsd:element>

 <xsd:element name='roEventTime' type='xsd:string'>
</xsd:element>

 <xsd:element name='roEventType' type='xsd:string'>
 </xsd:element>

 <xsd:element name='roReqAll'>
  <xsd:complexType/>
 </xsd:element>

 <xsd:element name='roSlug'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='roStatus'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='roTrigger' type='xsd:string'>
 </xsd:element>

 <xsd:element name='runContext'>
  <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:enumeration value="BROWSE"/>
	<xsd:enumeration value="EDIT"/>
	<xsd:enumeration value="CREATE"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='SN'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

<xsd:element name='startx' type='xsd:string'>
 </xsd:element>

 <xsd:element name='starty' type='xsd:string'>
 </xsd:element>

 <xsd:element name='status'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='statusDescription'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='storyID'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='storyNum'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='storyPresenter' type='xsd:string'>
 </xsd:element>

 <xsd:element name='storyPresenterRR' type='xsd:string'>
 </xsd:element>

 <xsd:element name='storySlug'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='swRev'>
 <xsd:simpleType>
   <xsd:restriction base="xsd:string">
    <xsd:maxLength value="128"/>
  </xsd:restriction>
</xsd:simpleType>
</xsd:element>

 <xsd:element name='tab' type='xsd:string'>
 </xsd:element>

 <xsd:element name='time' type='xsd:string'>
</xsd:element>

 <xsd:element name='userID' type='xsd:string'>
 </xsd:element>

 <xsd:element name='version' type='xsd:string'>
 </xsd:element>
</xsd:schema>
```

# 10. References and Resources

## 10.1 
The primary site for MOS protocol information is http://www.mosprotocol.com/.

## 10.2 XML FAQ 
http://www.ucc.ie/xml/ contains an extensive document of Frequently Asked Questions regarding XML. 

## 10.3 Recommended Reading 
Just XML: John E. Simpson; 1999. Prentice Hall PTR. ISBN 0-13-9434417-8. ($34.99)
XML for Dummies Quick Reference: Mariva H. Aviram; 1998. IDG Books Worldwide, Inc. ISBN 0-7645-0383-9. ($14.99) 
The Unicode Standard, Version 2.0: The Unicode Consortium. Addison-Wesley. ISBN 0-201-48345-9. ($62.95)

## 10.4 XML Web Sites 
The mission of XML.com is to help you discover XML and learn how this new Internet technology can solve real-world problems in information management and electronic commerce. http://www.xml.com/xml/pub/ 

XML.com的使命是帮助您了解XML，并了解这种新的Internet技术如何解决信息管理和电子商务中的实际问题。http://www.xml.com/xml/pub/

Robin Cover's XML resource page is perhaps the most useful and extensive available on the Web. http://www.oasis-open.org/cover/xml.html

Robin Cover的XML资源页面可能是Web上最有用和最广泛的可用页面。http://www.oasis-open.org/cover/xml.html
 
