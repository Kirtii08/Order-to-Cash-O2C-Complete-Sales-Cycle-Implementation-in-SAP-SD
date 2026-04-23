# Order-to-Cash (O2C) — Complete Sales Cycle | SAP SD
## Capstone Project | KIIT 2026

**Student:** Kirti Varma  
**Roll No:** 2304096  
**Batch:** ETC-3  
**Module:** SAP Sales & Distribution (SD)  

---

## Project Overview
This project implements the complete Order-to-Cash (O2C) business cycle using SAP SD module for a fictitious company — TechSell India Pvt. Ltd.

## Process Flow
1. Inquiry (VA11)
2. Quotation (VA21)
3. Sales Order (VA01)
4. Availability Check (ATP)
5. Outbound Delivery (VL01N) + Goods Issue (PGI)
6. Billing / Invoice (VF01)
7. Payment Clearing (F-28)

## Folder Structure
```
O2C_SAP_Project_KirtiVarma/
├── README.md                         — Project overview
├── Documentation/
│   └── O2C_SAP_Project_KirtiVarma.pdf   — Full project documentation
├── Configuration/
│   ├── 01_Org_Structure_Setup.md     — Company code, Sales Org setup
│   ├── 02_Master_Data.md             — Customer, Material, Pricing master
│   └── 03_O2C_Process_Steps.md       — Step-by-step process guide
└── Screenshots/
    └── (Add SAP transaction screenshots here)
```

## Tech Stack
- SAP S/4HANA / ECC 6.0
- SAP SD Module
- Integration: SAP MM, FI, WM
- SPRO / IMG for customization
