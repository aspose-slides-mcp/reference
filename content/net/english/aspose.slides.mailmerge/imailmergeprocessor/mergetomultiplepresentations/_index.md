---
title: MergeToMultiplePresentations
second_title: Aspose.Sildes for .NET API Reference
description: Creates a separate presentation for every data set of the data source fills it with the data and passes it to the handler. See MailMergedPresentationHandleraspose.slides.mailmerge/mailmergedpresentationhandler for the rules the handler must follow.
type: docs
weight: 10
url: /aspose.slides.mailmerge/imailmergeprocessor/mergetomultiplepresentations/
---

## MergeToMultiplePresentations(IPresentation, IMailMergeDataSource, MailMergedPresentationHandler) {#mergetomultiplepresentations}

Creates a separate presentation for every data set of the data source, fills it with the data and passes it to the handler. See [`MailMergedPresentationHandler`](../../mailmergedpresentationhandler) for the rules the handler must follow.

```csharp
public void MergeToMultiplePresentations(IPresentation template, IMailMergeDataSource source, 
    MailMergedPresentationHandler handler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| template | IPresentation | The template presentation. It is not modified. |
| source | IMailMergeDataSource | The data to fill the template with. |
| handler | MailMergedPresentationHandler | The method that receives every created presentation, for example to save it. The presentation is disposed after the handler returns. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *template*, *source* or *handler* is null. |
| ArgumentException | *template* contains no slides, or *source* contains no data sets. |

### See Also

* interface [IPresentation](../../../aspose.slides/ipresentation)
* interface [IMailMergeDataSource](../../imailmergedatasource)
* delegate [MailMergedPresentationHandler](../../mailmergedpresentationhandler)
* interface [IMailMergeProcessor](../../imailmergeprocessor)
* namespace [Aspose.Slides.MailMerge](../../imailmergeprocessor)
* assembly [Aspose.Slides](../../../)

---

## MergeToMultiplePresentations(IPresentation, Stream, MailMergedPresentationHandler) {#mergetomultiplepresentations_1}

Reads the data from a stream, creates a separate presentation for every data set, fills it with the data and passes it to the handler. The supported data formats are described in [`IMailMergeProcessor`](../../imailmergeprocessor). See [`MailMergedPresentationHandler`](../../mailmergedpresentationhandler) for the rules the handler must follow.

```csharp
public void MergeToMultiplePresentations(IPresentation template, Stream data, 
    MailMergedPresentationHandler handler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| template | IPresentation | The template presentation. It is not modified. |
| data | Stream | The stream with CSV, XLSX, JSON or XML data. The data is read from the current position. Streams that do not support seeking are supported. The stream is not closed. |
| handler | MailMergedPresentationHandler | The method that receives every created presentation, for example to save it. The presentation is disposed after the handler returns. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *template*, *data* or *handler* is null. |
| ArgumentException | *data* does not support reading, or *template* contains no slides. |
| NotSupportedException | The data format is not recognized. |
| InvalidDataException | The data does not follow the format. |

### See Also

* interface [IPresentation](../../../aspose.slides/ipresentation)
* delegate [MailMergedPresentationHandler](../../mailmergedpresentationhandler)
* interface [IMailMergeProcessor](../../imailmergeprocessor)
* namespace [Aspose.Slides.MailMerge](../../imailmergeprocessor)
* assembly [Aspose.Slides](../../../)

---

## MergeToMultiplePresentations(IPresentation, string, MailMergedPresentationHandler) {#mergetomultiplepresentations_2}

Reads the data from a file, creates a separate presentation for every data set, fills it with the data and passes it to the handler. The supported data formats are described in [`IMailMergeProcessor`](../../imailmergeprocessor). See [`MailMergedPresentationHandler`](../../mailmergedpresentationhandler) for the rules the handler must follow.

```csharp
public void MergeToMultiplePresentations(IPresentation template, string dataPath, 
    MailMergedPresentationHandler handler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| template | IPresentation | The template presentation. It is not modified. |
| dataPath | String | The path to a CSV, XLSX, JSON or XML file. The format is detected by the file content, not by the extension. |
| handler | MailMergedPresentationHandler | The method that receives every created presentation, for example to save it. The presentation is disposed after the handler returns. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *template* or *handler* is null. |
| ArgumentException | *dataPath* is null or empty, or *template* contains no slides. |
| FileNotFoundException | The file specified by *dataPath* does not exist. |
| NotSupportedException | The data format is not recognized. |
| InvalidDataException | The data does not follow the format. |

### See Also

* interface [IPresentation](../../../aspose.slides/ipresentation)
* delegate [MailMergedPresentationHandler](../../mailmergedpresentationhandler)
* interface [IMailMergeProcessor](../../imailmergeprocessor)
* namespace [Aspose.Slides.MailMerge](../../imailmergeprocessor)
* assembly [Aspose.Slides](../../../)

<!-- DO NOT EDIT: generated by xmldocmd for Aspose.Slides.dll -->
