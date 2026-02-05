# D365 Data Lineage & Data Flow Documentation

## Overview

This document provides comprehensive end-to-end data lineage for the D365 Finance data warehouse implementation using the medallion architecture (Bronze → Silver → Gold).

**Source System:** Microsoft Dynamics 365 Finance & Operations  
**Architecture Pattern:** Medallion (Bronze/Silver/Gold)  
**Primary Modules:** GL (General Ledger), AR (Accounts Receivable), AP (Accounts Payable), FA (Fixed Assets)

---

## Architecture Diagram

```mermaid
flowchart TB
    subgraph SOURCE["SOURCE SYSTEM"]
        D365["D365 Finance & Operations"]
    end
    
    subgraph BRONZE["D365_BRONZE (Raw Layer)"]
        direction TB
        GL_B["GL Schema<br/>24 Tables"]
        AR_B["AR Schema<br/>12 Tables"]
        AP_B["AP Schema<br/>14 Tables"]
        FA_B["FA Schema<br/>14 Tables"]
        SHARED_B["SHARED Schema<br/>16 Tables"]
    end
    
    subgraph SILVER["D365_SILVER (Cleansed Layer)"]
        direction TB
        DIM_S["DIMENSIONS Schema"]
        FACT_S["FACTS Schema"]
    end
    
    subgraph GOLD["D365_GOLD (Analytics Layer)"]
        direction TB
        DIM_G["DIMENSIONS Schema"]
        FACT_G["FACTS Schema"]
        SEM_G["SEMANTIC Schema"]
    end
    
    subgraph CONSUMERS["CONSUMERS"]
        SIGMA["Sigma Computing"]
        ANALYST["Cortex Analyst"]
        REPORTS["Financial Reports"]
    end
    
    D365 --> GL_B & AR_B & AP_B & FA_B & SHARED_B
    GL_B & AR_B & AP_B & FA_B & SHARED_B --> DIM_S & FACT_S
    DIM_S & FACT_S --> DIM_G & FACT_G
    DIM_G & FACT_G --> SEM_G
    SEM_G --> SIGMA & ANALYST & REPORTS
```

---

## Layer Details

### 1. D365_BRONZE (Raw/Landing Layer)

**Purpose:** Raw data landing zone with 1:1 mapping to D365 F&O tables. No transformations applied.

| Schema | Tables | Description |
|--------|--------|-------------|
| GL | 24 | General Ledger module - Chart of Accounts, Journals, Dimensions, Fiscal Calendar |
| AR | 12 | Accounts Receivable - Customers, Invoices, Payments, Settlements |
| AP | 14 | Accounts Payable - Vendors, Purchase Orders, Invoices, Payments |
| FA | 14 | Fixed Assets - Assets, Depreciation, Books, Disposals |
| SHARED | 16 | Cross-module reference data - Parties, Addresses, Payment Terms |

#### Bronze Tables Inventory

<details>
<summary><b>GL Schema (24 tables)</b></summary>

| Table | D365 Source | Description |
|-------|-------------|-------------|
| CURRENCY | Currency | Currency codes |
| DEFAULTDIMENSIONVIEW | DefaultDimensionView | Flattened default dimension values |
| DIMENSIONATTRIBUTE | DimensionAttribute | Financial dimension definitions |
| DIMENSIONATTRIBUTELEVELVALUE | DimensionAttributeLevelValue | Exploded dimension values per combination |
| DIMENSIONATTRIBUTEVALUE | DimensionAttributeValue | Financial dimension values |
| DIMENSIONATTRIBUTEVALUECOMBINATION | DimensionAttributeValueCombination | Ledger dimension value combinations |
| DIMENSIONATTRIBUTEVALUECOMBINATIONSTATUS | DimensionAttributeValueCombinationStatus | Ledger dimension combination status |
| EXCHANGERATE | ExchangeRate | Exchange rates |
| EXCHANGERATECURRENCYPAIR | ExchangeRateCurrencyPair | Currency pairs |
| EXCHANGERATETYPE | ExchangeRateType | Exchange rate types |
| FISCALCALENDAR | FiscalCalendar | Fiscal calendar definitions |
| FISCALCALENDARPERIOD | FiscalCalendarPeriod | Fiscal periods |
| FISCALCALENDARYEAR | FiscalCalendarYear | Fiscal years |
| GENERALJOURNALACCOUNTENTRY | GeneralJournalAccountEntry | **PRIMARY GL TRANSACTIONS** - Posted journal lines |
| GENERALJOURNALENTRY | GeneralJournalEntry | Posted journal entry headers |
| LEDGER | Ledger | Ledger setup per legal entity |
| LEDGERCHARTOFACCOUNTS | LedgerChartOfAccounts | Chart of Accounts definitions |
| LEDGERJOURNALTABLE | LedgerJournalTable | General journal headers |
| LEDGERJOURNALTRANS | LedgerJournalTrans | General journal lines |
| LEDGERPERIODMODULEACCESSCONTROL | LedgerPeriodModuleAccessControl | Period open/close status by module |
| MAINACCOUNT | MainAccount | Main accounts (Chart of Accounts) |
| MAINACCOUNTCATEGORY | MainAccountCategory | Main account categories |
| SUBLEDGERVOUCHERGENERALJOURNALENTRY | SubledgerVoucherGeneralJournalEntry | Voucher to General Journal Entry mapping |

</details>

<details>
<summary><b>AR Schema (12 tables)</b></summary>

| Table | D365 Source | Description |
|-------|-------------|-------------|
| CUSTBANKACCOUNT | CustBankAccount | Customer bank accounts |
| CUSTGROUP | CustGroup | Customer group definitions |
| CUSTINVOICEJOUR | CustInvoiceJour | Posted customer invoice headers |
| CUSTINVOICETRANS | CustInvoiceTrans | Posted customer invoice lines |
| CUSTPAYMJOURNALTRANS | CustPaymJournalTrans | Customer payment journal lines |
| CUSTPAYMMODERATVLE | CustPaymModeRatVle | Customer payment methods |
| CUSTSETTLEMENT | CustSettlement | Customer settlement/payment history |
| CUSTTABLE | CustTable | **CUSTOMER MASTER** |
| CUSTTRANS | CustTrans | **PRIMARY AR TRANSACTIONS** |
| CUSTTRANSOPEN | CustTransOpen | Open customer transactions for aging |
| SALESLINE | SalesLine | Sales order lines |
| SALESTABLE | SalesTable | Sales order headers |

</details>

<details>
<summary><b>AP Schema (14 tables)</b></summary>

| Table | D365 Source | Description |
|-------|-------------|-------------|
| PURCHLINE | PurchLine | Purchase order lines |
| PURCHTABLE | PurchTable | Purchase order headers |
| VENDAGINGPERIODLINES | VendAgingPeriodLines | Aging period definitions |
| VENDBANKACCOUNT | VendBankAccount | Vendor bank accounts |
| VENDGROUP | VendGroup | Vendor group definitions |
| VENDINVOICEACCOUNT | VendInvoiceAccount | Vendor invoice account mappings |
| VENDINVOICEJOUR | VendInvoiceJour | Posted vendor invoice headers |
| VENDINVOICETRANS | VendInvoiceTrans | Posted vendor invoice lines |
| VENDPAYMJOURNALTRANS | VendPaymJournalTrans | Vendor payment journal lines |
| VENDPAYMMODERATVLE | VendPaymModeRatVle | Vendor payment methods |
| VENDSETTLEMENT | VendSettlement | Vendor settlement/payment history |
| VENDTABLE | VendTable | **VENDOR MASTER** |
| VENDTRANS | VendTrans | **PRIMARY AP TRANSACTIONS** |
| VENDTRANSOPEN | VendTransOpen | Open vendor transactions for aging |

</details>

<details>
<summary><b>FA Schema (14 tables)</b></summary>

| Table | D365 Source | Description |
|-------|-------------|-------------|
| ASSETBOOK | AssetBook | Fixed asset value models/books |
| ASSETBOOKTABLE | AssetBookTable | Fixed asset value model setup |
| ASSETDEPBOOK | AssetDepBook | Fixed asset depreciation books (tax) |
| ASSETDEPBOOKTABLE | AssetDepBookTable | Fixed asset depreciation book setup |
| ASSETDEPBOOKTRANS | AssetDepBookTrans | Fixed asset depreciation book transactions |
| ASSETDEPRECIATIONPROFILE | AssetDepreciationProfile | Fixed asset depreciation profiles |
| ASSETDISPOSAL | AssetDisposal | Fixed asset disposal records |
| ASSETGROUP | AssetGroup | Fixed asset groups |
| ASSETLEDGERJOURNALTRANS | AssetLedgerJournalTrans | Fixed asset journal lines |
| ASSETLOCATION | AssetLocation | Fixed asset locations |
| ASSETPOSTINGPROFILE | AssetPostingProfile | Fixed asset posting profile headers |
| ASSETTABLE | AssetTable | **ASSET MASTER** |
| ASSETTRANS | AssetTrans | **PRIMARY FA TRANSACTIONS** |
| ASSETTRANSFER | AssetTransfer | Fixed asset transfer history |

</details>

<details>
<summary><b>SHARED Schema (16 tables)</b></summary>

| Table | D365 Source | Description |
|-------|-------------|-------------|
| BANKACCOUNTTABLE | BankAccountTable | Company bank accounts |
| COMPANYINFO | CompanyInfo | Legal entity/company information |
| DIRPARTYLOCATION | DirPartyLocation | Party to location mappings |
| DIRPARTYTABLE | DirPartyTable | Global party master (customers, vendors, workers) |
| DIRPERSON | DirPerson | Person records |
| DLVMODE | DlvMode | Modes of delivery |
| DLVTERM | DlvTerm | Delivery terms |
| HCMWORKER | HcmWorker | Worker/Employee records |
| LOGISTICSADDRESSCOUNTRYREGION | LogisticsAddressCountryRegion | Country/Region reference |
| LOGISTICSLOCATION | LogisticsLocation | Logistics locations |
| LOGISTICSPOSTALADDRESS | LogisticsPostalAddress | Postal addresses |
| NUMBERSEQUENCETABLE | NumberSequenceTable | Number sequences |
| OMOPERATINGUNIT | OMOperatingUnit | Operating units |
| PAYMTERM | PaymTerm | Payment terms |
| TAXGROUPHEADING | TaxGroupHeading | Sales tax group definitions |
| TAXITEMGROUPHEADING | TaxItemGroupHeading | Item sales tax group definitions |
| UNITOFMEASURE | UnitOfMeasure | Units of measure |

</details>

---

### 2. D365_SILVER (Cleansed/Conformed Layer)

**Purpose:** Cleansed, standardized, and conformed data with business keys and SCD Type 2 support for dimensions.

#### Silver Schema Overview

| Schema | Object Count | Purpose |
|--------|--------------|---------|
| DIMENSIONS | 6 tables | Conformed dimension entities |
| FACTS | 4 tables | Cleansed transaction/fact data |
| STAGING | - | Staging area for transformations |
| ORCHESTRATION | - | Pipeline orchestration objects |

#### Silver Dimensions

```mermaid
erDiagram
    CUSTOMER {
        NUMBER CUSTOMER_SK PK "Surrogate key"
        TEXT CUSTOMER_BK "Business key (ACCOUNTNUM)"
        TEXT COMPANY_CODE
        TEXT CUSTOMER_NAME
        TEXT CUSTOMER_GROUP_CODE
        TEXT CUSTOMER_SEGMENT
        BOOLEAN IS_CURRENT
        TIMESTAMP EFFECTIVE_FROM
        TIMESTAMP EFFECTIVE_TO
    }
    
    VENDOR {
        NUMBER VENDOR_SK PK "Surrogate key"
        TEXT VENDOR_BK "Business key (ACCOUNTNUM)"
        TEXT COMPANY_CODE
        TEXT VENDOR_NAME
        TEXT VENDOR_GROUP_CODE
        TEXT VENDOR_CATEGORY
        BOOLEAN IS_CURRENT
    }
    
    ACCOUNT {
        NUMBER ACCOUNT_SK PK "Surrogate key"
        TEXT ACCOUNT_BK "Business key (MAINACCOUNTID)"
        TEXT ACCOUNT_NUMBER
        TEXT ACCOUNT_NAME
        TEXT ACCOUNT_TYPE
        TEXT FINANCIAL_STATEMENT_LINE
        BOOLEAN IS_CURRENT
    }
    
    ASSET {
        NUMBER ASSET_SK PK "Surrogate key"
        TEXT ASSET_BK "Business key (ASSETID)"
        TEXT ASSET_NAME
        TEXT ASSET_GROUP_CODE
        TEXT ASSET_TYPE
        BOOLEAN IS_CURRENT
    }
    
    DATE {
        NUMBER DATE_SK PK "YYYYMMDD format"
        DATE CALENDAR_DATE
        NUMBER FISCAL_YEAR
        NUMBER FISCAL_QUARTER
        NUMBER FISCAL_MONTH
    }
    
    FISCAL_PERIOD {
        NUMBER FISCAL_PERIOD_SK PK
        TEXT FISCAL_PERIOD_BK "YYYY-PP format"
        NUMBER FISCAL_YEAR
        NUMBER PERIOD_NUMBER
    }
```

#### Silver Facts

```mermaid
erDiagram
    AR_TRANSACTIONS {
        NUMBER AR_TRANSACTION_SK PK
        TEXT CUSTOMER_BK FK
        NUMBER ACCOUNT_BK FK
        DATE TRANSACTION_DATE
        TEXT VOUCHER
        TEXT INVOICE_NUMBER
        TEXT TRANSACTION_TYPE
        NUMBER AMOUNT_ACCOUNTING
        NUMBER BALANCE_AMOUNT
        TEXT AGING_BUCKET
    }
    
    AP_TRANSACTIONS {
        NUMBER AP_TRANSACTION_SK PK
        TEXT VENDOR_BK FK
        NUMBER ACCOUNT_BK FK
        DATE TRANSACTION_DATE
        TEXT VOUCHER
        TEXT INVOICE_NUMBER
        TEXT TRANSACTION_TYPE
        NUMBER AMOUNT_ACCOUNTING
        NUMBER BALANCE_AMOUNT
        TEXT AGING_BUCKET
    }
    
    GL_JOURNAL_ENTRIES {
        NUMBER GL_ENTRY_SK PK
        TEXT ACCOUNT_BK FK
        NUMBER LEDGER_DIMENSION_BK FK
        DATE TRANSACTION_DATE
        TEXT VOUCHER
        TEXT JOURNAL_NUMBER
        NUMBER DEBIT_AMOUNT
        NUMBER CREDIT_AMOUNT
        TEXT SUBLEDGER_TYPE
    }
    
    ASSET_TRANSACTIONS {
        NUMBER ASSET_TRANSACTION_SK PK
        TEXT ASSET_BK FK
        NUMBER ACCOUNT_BK FK
        DATE TRANSACTION_DATE
        TEXT VOUCHER
        TEXT TRANSACTION_TYPE
        NUMBER TRANSACTION_AMOUNT_MST
    }
```

---

### 3. D365_GOLD (Analytics/Consumption Layer)

**Purpose:** Star schema optimized for analytics with pre-aggregated views and semantic layer for business users.

#### Gold Schema Overview

| Schema | Object Count | Purpose |
|--------|--------------|---------|
| DIMENSIONS | 6 tables | Star schema dimension tables |
| FACTS | 4 tables | Star schema fact tables |
| SEMANTIC | 11 views | Pre-joined views and semantic models |
| REPORTING | - | Pre-aggregated reporting tables |
| APPS | - | Application-specific objects |
| ORCHESTRATION | - | Pipeline orchestration |

#### Star Schema Design

```mermaid
erDiagram
    DIM_DATE ||--o{ FACT_GL : DATE_KEY
    DIM_DATE ||--o{ FACT_AR : DATE_KEY
    DIM_DATE ||--o{ FACT_AP : DATE_KEY
    DIM_DATE ||--o{ FACT_ASSET : DATE_KEY
    
    DIM_ACCOUNT ||--o{ FACT_GL : ACCOUNT_KEY
    DIM_ACCOUNT ||--o{ FACT_AR : ACCOUNT_KEY
    DIM_ACCOUNT ||--o{ FACT_AP : ACCOUNT_KEY
    DIM_ACCOUNT ||--o{ FACT_ASSET : ACCOUNT_KEY
    
    DIM_CUSTOMER ||--o{ FACT_AR : CUSTOMER_KEY
    DIM_VENDOR ||--o{ FACT_AP : VENDOR_KEY
    DIM_ASSET ||--o{ FACT_ASSET : ASSET_KEY
    DIM_FISCAL_PERIOD ||--o{ FACT_GL : FISCAL_PERIOD_KEY

    DIM_DATE {
        NUMBER DATE_KEY PK
        DATE FULL_DATE
        TEXT DAY_NAME
        TEXT MONTH_NAME
        TEXT QUARTER_NAME
        NUMBER YEAR_NUMBER
        NUMBER FISCAL_YEAR
        NUMBER FISCAL_QUARTER
    }
    
    DIM_CUSTOMER {
        NUMBER CUSTOMER_KEY PK
        TEXT CUSTOMER_ID
        TEXT CUSTOMER_NAME
        TEXT CUSTOMER_GROUP
        TEXT CUSTOMER_SEGMENT
        NUMBER CREDIT_LIMIT
    }
    
    DIM_VENDOR {
        NUMBER VENDOR_KEY PK
        TEXT VENDOR_ID
        TEXT VENDOR_NAME
        TEXT VENDOR_GROUP
        TEXT VENDOR_CATEGORY
    }
    
    DIM_ACCOUNT {
        NUMBER ACCOUNT_KEY PK
        TEXT ACCOUNT_NUMBER
        TEXT ACCOUNT_NAME
        TEXT ACCOUNT_TYPE
        TEXT STATEMENT_LINE
        TEXT NORMAL_BALANCE
    }
    
    DIM_ASSET {
        NUMBER ASSET_KEY PK
        TEXT ASSET_ID
        TEXT ASSET_NAME
        TEXT ASSET_GROUP
        TEXT ASSET_TYPE
        NUMBER NET_BOOK_VALUE
    }
    
    DIM_FISCAL_PERIOD {
        NUMBER FISCAL_PERIOD_KEY PK
        TEXT FISCAL_PERIOD_ID
        NUMBER FISCAL_YEAR
        NUMBER PERIOD_NUMBER
    }
    
    FACT_GL {
        NUMBER GL_ENTRY_KEY PK
        NUMBER DATE_KEY FK
        NUMBER ACCOUNT_KEY FK
        NUMBER FISCAL_PERIOD_KEY FK
        NUMBER DEBIT_AMOUNT
        NUMBER CREDIT_AMOUNT
        NUMBER NET_AMOUNT
    }
    
    FACT_AR {
        NUMBER AR_TRANSACTION_KEY PK
        NUMBER DATE_KEY FK
        NUMBER CUSTOMER_KEY FK
        NUMBER ACCOUNT_KEY FK
        NUMBER ACCOUNTING_AMOUNT
        NUMBER BALANCE_AMOUNT
    }
    
    FACT_AP {
        NUMBER AP_TRANSACTION_KEY PK
        NUMBER DATE_KEY FK
        NUMBER VENDOR_KEY FK
        NUMBER ACCOUNT_KEY FK
        NUMBER ACCOUNTING_AMOUNT
        NUMBER BALANCE_AMOUNT
    }
    
    FACT_ASSET {
        NUMBER ASSET_TRANSACTION_KEY PK
        NUMBER DATE_KEY FK
        NUMBER ASSET_KEY FK
        NUMBER ACCOUNT_KEY FK
        NUMBER TRANSACTION_AMOUNT
    }
```

---

## Detailed Lineage Mappings

### Customer Dimension Lineage

```mermaid
flowchart LR
    subgraph BRONZE
        CT[AR.CUSTTABLE]
        CG[AR.CUSTGROUP]
        DPT[SHARED.DIRPARTYTABLE]
        PT[SHARED.PAYMTERM]
    end
    
    subgraph SILVER
        SC[DIMENSIONS.CUSTOMER]
    end
    
    subgraph GOLD
        DC[DIMENSIONS.DIM_CUSTOMER]
    end
    
    CT --> SC
    CG --> SC
    DPT --> SC
    PT --> SC
    SC --> DC
```

| Gold Column | Silver Source | Bronze Source |
|-------------|---------------|---------------|
| CUSTOMER_KEY | CUSTOMER_SK | Generated |
| CUSTOMER_ID | CUSTOMER_BK | AR.CUSTTABLE.ACCOUNTNUM |
| CUSTOMER_NAME | CUSTOMER_NAME | SHARED.DIRPARTYTABLE.NAME via CUSTTABLE.PARTY |
| CUSTOMER_GROUP | CUSTOMER_GROUP_CODE | AR.CUSTTABLE.CUSTGROUP |
| CUSTOMER_GROUP_NAME | CUSTOMER_GROUP_NAME | AR.CUSTGROUP.NAME |
| CUSTOMER_SEGMENT | CUSTOMER_SEGMENT | Derived from CUSTGROUP |
| PAYMENT_TERMS | PAYMENT_TERMS_CODE | AR.CUSTTABLE.PAYMTERMID |
| PAYMENT_DAYS | PAYMENT_TERMS_DAYS | SHARED.PAYMTERM.NETDAYS |
| CREDIT_LIMIT | CREDIT_LIMIT | AR.CUSTTABLE.CREDITMAX |

### Vendor Dimension Lineage

```mermaid
flowchart LR
    subgraph BRONZE
        VT[AP.VENDTABLE]
        VG[AP.VENDGROUP]
        DPT[SHARED.DIRPARTYTABLE]
        PT[SHARED.PAYMTERM]
    end
    
    subgraph SILVER
        SV[DIMENSIONS.VENDOR]
    end
    
    subgraph GOLD
        DV[DIMENSIONS.DIM_VENDOR]
    end
    
    VT --> SV
    VG --> SV
    DPT --> SV
    PT --> SV
    SV --> DV
```

| Gold Column | Silver Source | Bronze Source |
|-------------|---------------|---------------|
| VENDOR_KEY | VENDOR_SK | Generated |
| VENDOR_ID | VENDOR_BK | AP.VENDTABLE.ACCOUNTNUM |
| VENDOR_NAME | VENDOR_NAME | SHARED.DIRPARTYTABLE.NAME via VENDTABLE.PARTY |
| VENDOR_GROUP | VENDOR_GROUP_CODE | AP.VENDTABLE.VENDGROUP |
| VENDOR_GROUP_NAME | VENDOR_GROUP_NAME | AP.VENDGROUP.NAME |
| VENDOR_CATEGORY | VENDOR_CATEGORY | Derived from VENDGROUP |
| PAYMENT_TERMS | PAYMENT_TERMS_CODE | AP.VENDTABLE.PAYMTERMID |
| PAYMENT_DAYS | PAYMENT_TERMS_DAYS | SHARED.PAYMTERM.NETDAYS |

### Account Dimension Lineage

```mermaid
flowchart LR
    subgraph BRONZE
        MA[GL.MAINACCOUNT]
        MAC[GL.MAINACCOUNTCATEGORY]
    end
    
    subgraph SILVER
        SA[DIMENSIONS.ACCOUNT]
    end
    
    subgraph GOLD
        DA[DIMENSIONS.DIM_ACCOUNT]
    end
    
    MA --> SA
    MAC --> SA
    SA --> DA
```

| Gold Column | Silver Source | Bronze Source |
|-------------|---------------|---------------|
| ACCOUNT_KEY | ACCOUNT_SK | Generated |
| ACCOUNT_NUMBER | ACCOUNT_NUMBER | GL.MAINACCOUNT.MAINACCOUNTID |
| ACCOUNT_NAME | ACCOUNT_NAME | GL.MAINACCOUNT.NAME |
| ACCOUNT_TYPE | ACCOUNT_TYPE | GL.MAINACCOUNT.TYPE (decoded) |
| ACCOUNT_CATEGORY | ACCOUNT_CATEGORY | GL.MAINACCOUNTCATEGORY.DESCRIPTION |
| STATEMENT_TYPE | FINANCIAL_STATEMENT_SECTION | Derived from ACCOUNT_TYPE |
| STATEMENT_LINE | FINANCIAL_STATEMENT_LINE | Mapped from ACCOUNT_CATEGORY |
| NORMAL_BALANCE | DEFAULT_DEBIT_CREDIT | Derived from ACCOUNT_TYPE |

### Asset Dimension Lineage

```mermaid
flowchart LR
    subgraph BRONZE
        AT[FA.ASSETTABLE]
        AG[FA.ASSETGROUP]
        AB[FA.ASSETBOOK]
        AL[FA.ASSETLOCATION]
    end
    
    subgraph SILVER
        SA[DIMENSIONS.ASSET]
    end
    
    subgraph GOLD
        DA[DIMENSIONS.DIM_ASSET]
    end
    
    AT --> SA
    AG --> SA
    AB --> SA
    AL --> SA
    SA --> DA
```

| Gold Column | Silver Source | Bronze Source |
|-------------|---------------|---------------|
| ASSET_KEY | ASSET_SK | Generated |
| ASSET_ID | ASSET_BK | FA.ASSETTABLE.ASSETID |
| ASSET_NAME | ASSET_NAME | FA.ASSETTABLE.NAME |
| ASSET_GROUP | ASSET_GROUP_CODE | FA.ASSETTABLE.ASSETGROUP |
| ASSET_GROUP_NAME | ASSET_GROUP_NAME | FA.ASSETGROUP.NAME |
| ASSET_TYPE | ASSET_TYPE | Derived from ASSETGROUP |
| ACQUISITION_DATE | ACQUISITION_DATE | FA.ASSETBOOK.ACQUISITIONDATE |
| ACQUISITION_COST | ACQUISITION_COST | FA.ASSETBOOK.ACQUISITIONPRICE |
| NET_BOOK_VALUE | CURRENT_NET_BOOK_VALUE | Calculated from ASSETTRANS |
| DEPRECIATION_METHOD | DEPRECIATION_METHOD | FA.ASSETBOOK.DEPRECIATIONMETHOD |

### Date Dimension Lineage

```mermaid
flowchart LR
    subgraph BRONZE
        FC[GL.FISCALCALENDAR]
        FCP[GL.FISCALCALENDARPERIOD]
        FCY[GL.FISCALCALENDARYEAR]
    end
    
    subgraph SILVER
        SD[DIMENSIONS.DATE]
        SFP[DIMENSIONS.FISCAL_PERIOD]
    end
    
    subgraph GOLD
        DD[DIMENSIONS.DIM_DATE]
        DFP[DIMENSIONS.DIM_FISCAL_PERIOD]
    end
    
    FC --> SD
    FCP --> SD
    FCY --> SD
    FCP --> SFP
    FCY --> SFP
    SD --> DD
    SFP --> DFP
```

### AR Transactions Fact Lineage

```mermaid
flowchart LR
    subgraph BRONZE
        CTR[AR.CUSTTRANS]
        CTO[AR.CUSTTRANSOPEN]
        CS[AR.CUSTSETTLEMENT]
        CIJ[AR.CUSTINVOICEJOUR]
    end
    
    subgraph SILVER
        SAR[FACTS.AR_TRANSACTIONS]
    end
    
    subgraph GOLD
        FAR[FACTS.FACT_AR]
    end
    
    CTR --> SAR
    CTO --> SAR
    CS --> SAR
    CIJ --> SAR
    SAR --> FAR
```

| Gold Column | Silver Source | Bronze Source |
|-------------|---------------|---------------|
| AR_TRANSACTION_KEY | AR_TRANSACTION_SK | Generated |
| DATE_KEY | TRANSACTION_DATE | AR.CUSTTRANS.TRANSDATE (YYYYMMDD) |
| CUSTOMER_KEY | CUSTOMER_BK | AR.CUSTTRANS.ACCOUNTNUM (lookup) |
| ACCOUNT_KEY | ACCOUNT_BK | AR.CUSTTRANS.ACCOUNTNUM → MAINACCOUNT (lookup) |
| VOUCHER | VOUCHER | AR.CUSTTRANS.VOUCHER |
| INVOICE_NUMBER | INVOICE_NUMBER | AR.CUSTTRANS.INVOICE |
| TRANSACTION_TYPE | TRANSACTION_TYPE | AR.CUSTTRANS.TRANSTYPE (decoded) |
| TRANSACTION_AMOUNT | AMOUNT_TRANSACTION | AR.CUSTTRANS.AMOUNTCUR |
| ACCOUNTING_AMOUNT | AMOUNT_ACCOUNTING | AR.CUSTTRANS.AMOUNTMST |
| BALANCE_AMOUNT | BALANCE_AMOUNT | AR.CUSTTRANSOPEN.AMOUNTCUR (sum of open) |
| SETTLEMENT_AMOUNT | SETTLEMENT_AMOUNT | AR.CUSTSETTLEMENT.SETTLEAMOUNTCUR (sum) |
| IS_CLOSED | IS_CLOSED | BALANCE_AMOUNT = 0 |
| DAYS_OUTSTANDING | DAYS_OUTSTANDING | CURRENT_DATE - DUE_DATE |
| AGING_BUCKET | AGING_BUCKET | Calculated bucket |

### AP Transactions Fact Lineage

```mermaid
flowchart LR
    subgraph BRONZE
        VTR[AP.VENDTRANS]
        VTO[AP.VENDTRANSOPEN]
        VS[AP.VENDSETTLEMENT]
        VIJ[AP.VENDINVOICEJOUR]
    end
    
    subgraph SILVER
        SAP[FACTS.AP_TRANSACTIONS]
    end
    
    subgraph GOLD
        FAP[FACTS.FACT_AP]
    end
    
    VTR --> SAP
    VTO --> SAP
    VS --> SAP
    VIJ --> SAP
    SAP --> FAP
```

| Gold Column | Silver Source | Bronze Source |
|-------------|---------------|---------------|
| AP_TRANSACTION_KEY | AP_TRANSACTION_SK | Generated |
| DATE_KEY | TRANSACTION_DATE | AP.VENDTRANS.TRANSDATE (YYYYMMDD) |
| VENDOR_KEY | VENDOR_BK | AP.VENDTRANS.ACCOUNTNUM (lookup) |
| ACCOUNT_KEY | ACCOUNT_BK | AP.VENDTRANS.ACCOUNTNUM → MAINACCOUNT (lookup) |
| VOUCHER | VOUCHER | AP.VENDTRANS.VOUCHER |
| INVOICE_NUMBER | INVOICE_NUMBER | AP.VENDTRANS.INVOICE |
| TRANSACTION_TYPE | TRANSACTION_TYPE | AP.VENDTRANS.TRANSTYPE (decoded) |
| TRANSACTION_AMOUNT | AMOUNT_TRANSACTION | AP.VENDTRANS.AMOUNTCUR |
| ACCOUNTING_AMOUNT | AMOUNT_ACCOUNTING | AP.VENDTRANS.AMOUNTMST |
| BALANCE_AMOUNT | BALANCE_AMOUNT | AP.VENDTRANSOPEN.AMOUNTCUR (sum of open) |
| SETTLEMENT_AMOUNT | SETTLEMENT_AMOUNT | AP.VENDSETTLEMENT.SETTLEAMOUNTCUR (sum) |
| IS_CLOSED | IS_CLOSED | BALANCE_AMOUNT = 0 |
| DAYS_OUTSTANDING | DAYS_OUTSTANDING | CURRENT_DATE - DUE_DATE |
| AGING_BUCKET | AGING_BUCKET | Calculated bucket |

### GL Journal Entries Fact Lineage

```mermaid
flowchart LR
    subgraph BRONZE
        GJAE[GL.GENERALJOURNALACCOUNTENTRY]
        GJE[GL.GENERALJOURNALENTRY]
        SVGJE[GL.SUBLEDGERVOUCHERGENERALJOURNALENTRY]
    end
    
    subgraph SILVER
        SGL[FACTS.GL_JOURNAL_ENTRIES]
    end
    
    subgraph GOLD
        FGL[FACTS.FACT_GL]
    end
    
    GJAE --> SGL
    GJE --> SGL
    SVGJE --> SGL
    SGL --> FGL
```

| Gold Column | Silver Source | Bronze Source |
|-------------|---------------|---------------|
| GL_ENTRY_KEY | GL_ENTRY_SK | Generated |
| DATE_KEY | TRANSACTION_DATE | GL.GENERALJOURNALENTRY.ACCOUNTINGDATE (YYYYMMDD) |
| ACCOUNT_KEY | ACCOUNT_BK | GL.GENERALJOURNALACCOUNTENTRY.MAINACCOUNT (lookup) |
| FISCAL_PERIOD_KEY | FISCAL_PERIOD_BK | GL.GENERALJOURNALENTRY.FISCALCALENDARPERIOD (lookup) |
| JOURNAL_NUMBER | JOURNAL_NUMBER | GL.GENERALJOURNALENTRY.JOURNALNUMBER |
| VOUCHER | VOUCHER | GL.GENERALJOURNALENTRY.SUBLEDGERVOUCHER |
| DEBIT_AMOUNT | DEBIT_AMOUNT | IF ISCREDIT=0 THEN ACCOUNTINGCURRENCYAMOUNT |
| CREDIT_AMOUNT | CREDIT_AMOUNT | IF ISCREDIT=1 THEN ABS(ACCOUNTINGCURRENCYAMOUNT) |
| NET_AMOUNT | NET_AMOUNT | DEBIT_AMOUNT - CREDIT_AMOUNT |
| SUBLEDGER_TYPE | SUBLEDGER_TYPE | Derived from POSTINGTYPE |
| SUBLEDGER_VOUCHER | SUBLEDGER_VOUCHER | GL.SUBLEDGERVOUCHERGENERALJOURNALENTRY.VOUCHER |

### Asset Transactions Fact Lineage

```mermaid
flowchart LR
    subgraph BRONZE
        ATR[FA.ASSETTRANS]
        ADBT[FA.ASSETDEPBOOKTRANS]
        ALJT[FA.ASSETLEDGERJOURNALTRANS]
    end
    
    subgraph SILVER
        SFA[FACTS.ASSET_TRANSACTIONS]
    end
    
    subgraph GOLD
        FFAT[FACTS.FACT_ASSET]
    end
    
    ATR --> SFA
    ADBT --> SFA
    ALJT --> SFA
    SFA --> FFAT
```

| Gold Column | Silver Source | Bronze Source |
|-------------|---------------|---------------|
| ASSET_TRANSACTION_KEY | ASSET_TRANSACTION_SK | Generated |
| DATE_KEY | TRANSACTION_DATE | FA.ASSETTRANS.TRANSDATE (YYYYMMDD) |
| ASSET_KEY | ASSET_BK | FA.ASSETTRANS.ASSETID (lookup) |
| ACCOUNT_KEY | ACCOUNT_BK | FA.ASSETTRANS posting setup (lookup) |
| VOUCHER | VOUCHER | FA.ASSETTRANS.VOUCHER |
| BOOK_CODE | BOOK_CODE | FA.ASSETTRANS.BOOKID |
| TRANSACTION_TYPE | TRANSACTION_TYPE | FA.ASSETTRANS.TRANSTYPE (decoded) |
| TRANSACTION_AMOUNT | TRANSACTION_AMOUNT_MST | FA.ASSETTRANS.AMOUNTMST |
| FISCAL_YEAR | FISCAL_YEAR | FA.ASSETTRANS.FISCALYEAR |
| FISCAL_PERIOD | FISCAL_PERIOD | FA.ASSETTRANS.FISCALPERIOD |

---

## Semantic Layer Views

The SEMANTIC schema in D365_GOLD provides pre-joined views optimized for BI tools and Cortex Analyst.

### View Dependencies

```mermaid
flowchart TB
    subgraph FACTS
        FAR[FACT_AR]
        FAP[FACT_AP]
        FGL[FACT_GL]
        FFAT[FACT_ASSET]
    end
    
    subgraph DIMENSIONS
        DD[DIM_DATE]
        DC[DIM_CUSTOMER]
        DV[DIM_VENDOR]
        DA[DIM_ACCOUNT]
        DAST[DIM_ASSET]
        DFP[DIM_FISCAL_PERIOD]
    end
    
    subgraph SEMANTIC["SEMANTIC VIEWS"]
        VAR[VW_AR_ANALYSIS]
        VAP[VW_AP_ANALYSIS]
        VIS[VW_INCOME_STATEMENT]
        VBS[VW_BALANCE_SHEET]
        VTB[VW_TRIAL_BALANCE]
        VCF[VW_CASH_FLOW]
        VFA[VW_FIXED_ASSET_ANALYSIS]
        VRC[VW_REVENUE_BY_CUSTOMER]
        VSV[VW_SPEND_BY_VENDOR]
        VEK[VW_EXECUTIVE_KPIS]
    end
    
    FAR --> VAR
    DC --> VAR
    DA --> VAR
    DD --> VAR
    
    FAP --> VAP
    DV --> VAP
    DA --> VAP
    DD --> VAP
    
    FGL --> VIS & VBS & VTB & VCF
    DA --> VIS & VBS & VTB & VCF
    DD --> VIS & VBS & VCF
    DFP --> VIS & VBS & VTB
    
    FFAT --> VFA
    DAST --> VFA
    DA --> VFA
    DD --> VFA
    
    FAR --> VRC & VEK
    DC --> VRC
    DD --> VRC & VEK
    
    FAP --> VSV & VEK
    DV --> VSV
    DD --> VSV & VEK
    
    FFAT --> VEK
```

### Semantic View Summary

| View | Purpose | Key Measures | Primary Use Case |
|------|---------|--------------|------------------|
| VW_AR_ANALYSIS | AR transaction analysis | Transaction/Balance/Settlement amounts, Aging buckets | Collections, Revenue analysis |
| VW_AP_ANALYSIS | AP transaction analysis | Expense/Balance/Settlement amounts, Aging buckets | Spend analysis, Cash flow planning |
| VW_INCOME_STATEMENT | P&L reporting | Debit/Credit/Statement amounts | Income statement, P&L reports |
| VW_BALANCE_SHEET | Balance sheet reporting | Debit/Credit/Balance amounts | Balance sheet, Financial position |
| VW_TRIAL_BALANCE | Period-end reporting | Total Debits/Credits, Ending balance | Reconciliation, Audit support |
| VW_CASH_FLOW | Cash flow analysis | Cash In/Out, Net Cash Flow | Liquidity analysis |
| VW_FIXED_ASSET_ANALYSIS | Asset lifecycle | Acquisition/Depreciation/Disposal amounts | CapEx reporting, Asset management |
| VW_REVENUE_BY_CUSTOMER | Customer metrics | Gross/Net Revenue, AR Aging | Customer profitability |
| VW_SPEND_BY_VENDOR | Vendor metrics | Gross/Net Spend, AP Aging | Vendor management, Procurement |
| VW_EXECUTIVE_KPIS | Executive dashboard | Revenue, Expenses, Margin, Working Capital | Executive reporting |

---

## Data Flow Summary

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           D365 Finance & Operations                              │
│  (Source ERP System - Modules: GL, AR, AP, FA)                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              D365_BRONZE                                         │
│  ┌────────────┬────────────┬────────────┬────────────┬────────────┐            │
│  │  GL (24)   │  AR (12)   │  AP (14)   │  FA (14)   │ SHARED(16) │            │
│  │            │            │            │            │            │            │
│  │ MainAccount│ CustTable  │ VendTable  │ AssetTable │ DirParty   │            │
│  │ GL Journals│ CustTrans  │ VendTrans  │ AssetTrans │ PaymTerm   │            │
│  │ Dimensions │ Invoices   │ Invoices   │ DepBooks   │ Addresses  │            │
│  │ Fiscal Cal │ Settlements│ Settlements│ Disposals  │ Currency   │            │
│  └────────────┴────────────┴────────────┴────────────┴────────────┘            │
│  Raw 1:1 copy from D365 - No transformations                                   │
└─────────────────────────────────────────────────────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │ CLEANSE         │ CONFORM         │
                    │ - Standardize   │ - Business keys │
                    │ - Deduplicate   │ - SCD Type 2    │
                    │ - Data quality  │ - Calculated    │
                    ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              D365_SILVER                                         │
│  ┌─────────────────────────────┐  ┌─────────────────────────────┐              │
│  │      DIMENSIONS (6)         │  │        FACTS (4)            │              │
│  │                             │  │                             │              │
│  │  CUSTOMER  (SCD2)          │  │  AR_TRANSACTIONS            │              │
│  │  VENDOR    (SCD2)          │  │  AP_TRANSACTIONS            │              │
│  │  ACCOUNT   (SCD2)          │  │  GL_JOURNAL_ENTRIES         │              │
│  │  ASSET     (SCD2)          │  │  ASSET_TRANSACTIONS         │              │
│  │  DATE                       │  │                             │              │
│  │  FISCAL_PERIOD             │  │                             │              │
│  └─────────────────────────────┘  └─────────────────────────────┘              │
│  Conformed dimensions with surrogate keys, cleansed facts with business keys   │
└─────────────────────────────────────────────────────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │ STAR SCHEMA     │ PRE-JOIN        │
                    │ - Surrogate FK  │ - Denormalize   │
                    │ - Optimized     │ - Pre-aggregate │
                    ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                               D365_GOLD                                          │
│  ┌─────────────────────────────┐  ┌─────────────────────────────┐              │
│  │    DIMENSIONS (6)           │  │       FACTS (4)             │              │
│  │                             │  │                             │              │
│  │  DIM_CUSTOMER              │  │  FACT_AR                    │              │
│  │  DIM_VENDOR                │  │  FACT_AP                    │              │
│  │  DIM_ACCOUNT               │  │  FACT_GL                    │              │
│  │  DIM_ASSET                 │  │  FACT_ASSET                 │              │
│  │  DIM_DATE                  │  │                             │              │
│  │  DIM_FISCAL_PERIOD         │  │                             │              │
│  └─────────────────────────────┘  └─────────────────────────────┘              │
│                                                                                 │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                        SEMANTIC (11 views)                               │   │
│  │                                                                          │   │
│  │  VW_AR_ANALYSIS    VW_AP_ANALYSIS       VW_INCOME_STATEMENT             │   │
│  │  VW_BALANCE_SHEET  VW_TRIAL_BALANCE     VW_CASH_FLOW                    │   │
│  │  VW_FIXED_ASSET_ANALYSIS   VW_REVENUE_BY_CUSTOMER                       │   │
│  │  VW_SPEND_BY_VENDOR   VW_EXECUTIVE_KPIS   SEMANTIC_MODEL_INFO          │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│  Star schema with surrogate keys, pre-joined semantic views                     │
└─────────────────────────────────────────────────────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    ▼                 ▼                 ▼
            ┌─────────────┐  ┌──────────────┐  ┌─────────────┐
            │   Sigma     │  │   Cortex     │  │  Financial  │
            │  Computing  │  │   Analyst    │  │   Reports   │
            └─────────────┘  └──────────────┘  └─────────────┘
```

---

## Object Counts Summary

| Database | Schema | Tables | Views | Total |
|----------|--------|--------|-------|-------|
| D365_BRONZE | GL | 24 | 0 | 24 |
| D365_BRONZE | AR | 12 | 0 | 12 |
| D365_BRONZE | AP | 14 | 0 | 14 |
| D365_BRONZE | FA | 14 | 0 | 14 |
| D365_BRONZE | SHARED | 16 | 0 | 16 |
| **D365_BRONZE Total** | | **80** | **0** | **80** |
| D365_SILVER | DIMENSIONS | 6 | 0 | 6 |
| D365_SILVER | FACTS | 4 | 0 | 4 |
| **D365_SILVER Total** | | **10** | **0** | **10** |
| D365_GOLD | DIMENSIONS | 6 | 0 | 6 |
| D365_GOLD | FACTS | 4 | 0 | 4 |
| D365_GOLD | SEMANTIC | 0 | 11 | 11 |
| **D365_GOLD Total** | | **10** | **11** | **21** |
| **GRAND TOTAL** | | **100** | **11** | **111** |

---

## Key Business Rules

### Aging Bucket Calculation
```sql
CASE 
    WHEN DAYS_OUTSTANDING <= 30 THEN 'Current'
    WHEN DAYS_OUTSTANDING BETWEEN 31 AND 60 THEN '31-60 Days'
    WHEN DAYS_OUTSTANDING BETWEEN 61 AND 90 THEN '61-90 Days'
    ELSE '90+ Days'
END AS AGING_BUCKET
```

### Account Type Mapping
| D365 TYPE Code | Account Type | Normal Balance | Statement |
|----------------|--------------|----------------|-----------|
| 0 | Asset | Debit | Balance Sheet |
| 1 | Liability | Credit | Balance Sheet |
| 2 | Equity | Credit | Balance Sheet |
| 3 | Revenue | Credit | Income Statement |
| 4 | Expense | Debit | Income Statement |

### Transaction Type Decoding
| AR/AP TRANSTYPE | Description |
|-----------------|-------------|
| 0 | None |
| 1 | Invoice |
| 2 | Payment |
| 3 | Settlement |
| 4 | Interest |
| 5 | Fee |
| 9 | Credit Note |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-05 | Cortex Code | Initial lineage documentation |

