erDiagram LTMDocumentClassification { string DocumentClassificationId PK string DocumentClassificationLetterId FK string DocumentClassificationTypeId FK string ReportId FK string BankTransactionType FK ... } LTMDocumentClassificationLetter { string Id PK string Name string Prefix } LTMDocumentClassificationType { string DocumentClassificationTypeId PK ... } LTMReport { string ReportId PK ... } BankTransType { string BankTransType PK ... } LTMDocumentClassificationCollectPaymDoc { string DocumentClassificationId FK ... } LTMDocumentClassificationJournalName { string DocumentClassificationId FK ... } LTMDocumentClassificationSalesPoint { string DocumentClassificationId FK ... } LTMDocumentClassificationDimension { string DocumentClassificationId FK ... } LTMCustVendDocumentClass { string DocumentClassificationId FK ... } LTMDocumentClassificationMask { string DocumentClassificationId FK ... }
LTMDocumentClassification }o--|| LTMDocumentClassificationLetter : "DocumentClassificationLetterId"
LTMDocumentClassification }o--|| LTMDocumentClassificationType : "DocumentClassificationTypeId"
LTMDocumentClassification }o--|| LTMReport : "ReportId"
LTMDocumentClassification }o--|| BankTransType : "BankTransactionType"

LTMDocumentClassification ||--o{ LTMDocumentClassificationCollectPaymDoc : "DocumentClassificationId"
LTMDocumentClassification ||--o{ LTMDocumentClassificationJournalName : "DocumentClassificationId"
LTMDocumentClassification ||--o{ LTMDocumentClassificationSalesPoint : "DocumentClassificationId"
LTMDocumentClassification ||--o{ LTMDocumentClassificationDimension : "DocumentClassificationId"
LTMDocumentClassification ||--o{ LTMCustVendDocumentClass : "DocumentClassificationId"
LTMDocumentClassification ||--o{ LTMDocumentClassificationMask : "DocumentClassificationId"