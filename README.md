# SAP_SD_Process_StepbyStep
Invoice Create

VA01 - Create Sales Order
VL10C - Create Delivery(with Sales Order No)
VT01N - Create Shipment(with Outbound Delivery Number)

Invoice Cancel

VF11 - with Document No/Invoice No
VL09 - Reverse PGI with Outbound Number
VL02N  - Delete Outbound
VA02- Delete / Reject Sales order

Return

VA01 / ZSD_Return_ORD : Create Return Order
VL10C: Create Return Delivery
VL02N: Post Goods Receipt - PGR
VF01 - Create Billing Doc / Credit Memo for Return 

Return Cancel

VF11 - Cancel billing/credit memo
VL09 -Reverse Goods Receipt
VL02N  -- Delete Delivery
VA02 - Reject Return Order
