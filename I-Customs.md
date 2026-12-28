# I-Customs

There are many documents but we only consider these four :

1. Commercial Invoice
2. EAD (Export Accompanying Document)
3. Bill of Lading
4. Packing list

there is one more document but its rare **CMR**.

## Documents Structure

Each document have two parts :

1. Header
2. Body

### Header Rules :

- Each field of header can be taken once only. **Important : ** in invoice document information about sender/receiver can occur multiple times but we will label it only once.

### Body Rules :

- Each field in body can have multiple entries of same type but each field have unique attributes same attribute can't appear in one record twice. **Example : ** as each item have commodity/tariff code so one item can't have two commodity/tariff codes.

## Commercial Invoice

This document have most of the data for example :

- Sender/Consignor/Shipper information
- Receiver/Consignee information
- Locations (origin, destination)

etc and there are many other informative things about goods which are being shipped.

### Rules to Label Commercial Invoice

- No bounding box can have two different labels
- We can't label same field data twice for example if they have given senders data twice in one page then we will label it as sender data from one place and at other place we will label it as `other`.
- We will label information of same field from same location in page. For example if we have one document having 10 pages all pages have same layout/template and sender's information is in header and footer mean same information twice in each page one is in header and second is in footer if we label sender information from header at first page then we will label sender information from header in other 9 pages we can't label it from footer but if few pages don't have header then we will label sender information from footer.
- Header shipment labels will be labeled only once in same template and same invoice.

### Labels we have for commercial Invoice

#### Header Level Labels

##### Parties Labels

| **Label**            | **Party** |
| -------------------- | --------- |
| `consignee_name`     | Consignee |
| `consignee_street`   | Consignee |
| `consignee_postcode` | Consignee |
| `consignee_city`     | Consignee |
| `consignee_country`  | Consignee |
| `consignee_id`       | Consignee |
| `consignee_vat`      | Consignee |
| `consignor_name`     | Consignor |
| `consignor_street`   | Consignor |
| `consignor_postcode` | Consignor |
| `consignor_city`     | Consignor |
| `consignor_country`  | Consignor |
| `consignor_id`       | Consignor |
| `consignor_vat`      | Consignor |

##### Shipment Labels

| **Label**              | **Category**           |
| ---------------------- | ---------------------- |
| `transport_means`      | Transport & Routing    |
| `port_of_discharge`    | Transport & Routing    |
| `departure_country`    | Transport & Routing    |
| `destination_country`  | Transport & Routing    |
| `reference_number_ucr` | Reference & Trade      |
| `trade_term`           | Reference & Trade      |
| `H-country_of_origin`  | Shipment Header (`H-`) |
| `H-total_packages`     | Shipment Header (`H-`) |
| `H-package_type`       | Shipment Header (`H-`) |
| `H-total_gross_mass`   | Shipment Header (`H-`) |
| `H-total_net_mass`     | Shipment Header (`H-`) |
| `H-total_amount`       | Shipment Header (`H-`) |
| `H-commodity_code`     | Shipment Header (`H-`) |
| `H-currency`           | Shipment Header (`H-`) |
| `H-unit`               | Shipment Header (`H-`) |
| `H-discount`           | Shipment Header (`H-`) |
| `H-container_number`   | Shipment Header (`H-`) |
| `H-other_charges`      | Shipment Header (`H-`) |
| `H-CPC`                | Shipment Header (`H-`) |
| `H-preferential`       | Shipment Header (`H-`) |
| `H-REX`                | Shipment Header (`H-`) |

#### Body Level Labels

| **Label**           | **Category**       |
| ------------------- | ------------------ |
| `sku`               | Item / Line Item   |
| `description`       | Item / Line Item   |
| `E-description`     | Item / Line Item   |
| `commodity_code`    | Item / Line Item   |
| `package_type`      | Packaging          |
| `package_quantity`  | Packaging          |
| `country_of_origin` | Origin & Customs   |
| `net_mass`          | Weight             |
| `gross_mass`        | Weight             |
| `tariff_quantity`   | Customs & Quantity |
| `unit`              | Customs & Quantity |
| `other_charges`     | Pricing / Charges  |
| `amount`            | Pricing / Charges  |
| `preferential`      | Origin & Customs   |
| `cpc`               | Origin & Customs   |

#### Others

| **Label** |                                                              |
| --------- | ------------------------------------------------------------ |
| `other`   | we use this for ever text, image, logo which is not related to our 50 labels for example there is information about sales policy terms which have nothing to do with our interest data so we label it as other. |

#### `package_type`

For `package_type` and `H-package_type` labels we have some verified package types which are provided by UK customs but most common types which we accept, other than these will be labeled as Others.

| **Package Type** | **Code** | **Unit**     | **Code** |
| ---------------- | -------- | ------------ | -------- |
| Pallet           | `PX`     | Kilogram     | `KGM`    |
| Packages         | `PK`     | Gram         | `GRM`    |
| Cartons          | `CT`     | Metric tonne | `TNE`    |
| Box              | `BX`     | Piece        | `PCE`    |
| Bag              | `BG`     | Number       | `NMB`    |
| Colli            | `CL`     | Pair         | `PR`     |
| Crate            | `CR`     | Dozen        | `DZN`    |
| Drum             | `DR`     | Set          | `SET`    |
| Sack             | `SA`     | Metre        | `MTR`    |
| Case             | `CS`     | Centimeter   | `CMT`    |
| Bundle           | `BE`     | Square meter | `MTK`    |
| Roll             | `RO`     | Cubic meter  | `MTQ`    |
| Reel             | `RL`     | Liter        | `LTR`    |

#### `H-other_charges`

##### Rules

- If any amount is contributing in total amount of Invoice then it will be consider as H_other_charges.
- If amount of any charges given below is zero it will be labeled as H-other_charges.

##### Common H-other_charges

We only consider these as other charges for header.

- Freight Charges
- Other Charges
- Additional Charges
- Carriage Charges
- Vat Charges without percentage symbol
- Shipping Charges 
- Tax Charges
- Insurance Charges

#### `trade_term`

| **Trade Term**                 | **Code** |
| ------------------------------ | -------- |
| Ex Works                       | `EXW`    |
| Free Carrier                   | `FCA`    |
| Carriage Paid To               | `CPT`    |
| Carriage and Insurance Paid To | `CIP`    |
| Delivered at Place             | `DAP`    |
| Delivered at Place Unloaded    | `DPU`    |
| Delivered Duty Paid            | `DDP`    |
| Free Alongside Ship            | `FAS`    |
| Free on Board                  | `FOB`    |
| Cost and Freight               | `CFR`    |
| Cost, Insurance and Freight    | `CIF`    |

### Check-Validate On-line Links

- To check if VAT No. of Consignee/Consignor is correct or not. **[Link.](https://www.iban.com/vat-checker)**
- To check if EORI No. of Consignee/Consignor is correct or not. **[Link](https://www.tax.service.gov.uk/check-eori-number)**
- To check Commodity code validation. **[Link](https://www.trade-tariff.service.gov.uk/find_commodity)**
- To check Package type. **[Link](https://docs.peppol.eu/logistics/codelist/UNECERec21/)**

### Preference Table

| **Category**        | **Priority 1 (Highest)** | **Priority 2**  | **Priority 3**   | **Priority 4** | **Priority 5 (Lowest / Fallback)**                           |
| ------------------- | ------------------------ | --------------- | ---------------- | -------------- | ------------------------------------------------------------ |
| **Consignor Party** | `Consignor`              | `Exporter`      | `Sender`         | `Shipper`      | —                                                            |
| **Consignee Party** | `Consignee`              | `Importer`      | `Receiver`       | —              | —                                                            |
| **Package Type**    | `Pallet` (`PX`)          | `Carton` (`CT`) | `Package` (`PK`) | `Box` (`BX`)   | Any other valid UN/ECE code (e.g., `Bag`, `Crate`, `Drum`, `Case`) |

## EAD Export Accompanying Document

An EAD is the official customs summary document that travels with goods leaving a customs territory after an electronic export declaration is approved.

### Document Identification & Header Control

| **Codes (Annex B / CDS / SAD)**                              | **Label**               |
| ------------------------------------------------------------ | ----------------------- |
| `[12 09]`, `DE 2/5`                                          | LRN_No                  |
| `[12 08]`, `(7)`, `DE 2/4`                                   | Reference Number        |
| `[12 08]`, `(7)`, `DE 2/4`                                   | Commercial_Reference_no |
| `MRN` *(no Annex B D.E. box; printed top-right barcode / BCP MRN on BC-EAD)* | MRN_No                  |
| `[15 09]`, `DE 1/7` *(Issuing / Acceptance date)*            | Issuing_Date            |
| `(5)`, `DE 1/9`                                              | H_Items                 |
| `[18 06]` , `(6)`, `DE 6/18`                                 | H_Total_Packages        |
| `[18 04]` , `DE 6/5`                                         | H_Gross_Mass            |
| `[18 01]` , `DE 6/1`                                         | H_Net_Mass              |

### Parties Involved

| **Codes (Annex B / CDS / SAD)**                    | **Label**                  |
| -------------------------------------------------- | -------------------------- |
| `[13 01]`, `[13 02]`, `(2)`, `DE 3/1`, `DE 3/2`    | Consignor Information      |
| `[13 03]`, `(8)`, `DE 3/9`, `DE 3/10`              | Consignee Information      |
| `[13 05]`, `(14)`, `DE 3/17`, `DE 3/18`            | Declarant Information      |
| `[13 06]`, `(14)`, `DE 3/19`, `DE 3/20`, `DE 3/21` | Representative Information |

### Countries, Geography & Locations

| **Codes (Annex B / CDS / SAD)**       | **Label**             |
| ------------------------------------- | --------------------- |
| `[16 07]`, `(15)`, `(15a)`, `DE 5/14` | Country of Deperature |
| `[16 03]`, `(17)`, `(17a)`, `DE 5/8`  | Destination Country   |
| `[16 08]`, `(34a)`, `DE 5/15`         | country_of_origin     |
| `[16 15]`, `(30)`, `DE 5/23`          | Location_of_Goods     |

### Transport & Border Vehicle Information

| **Codes (Annex B / CDS / SAD)** | **Label**                       |
| ------------------------------- | ------------------------------- |
| `[19 03]`, `(25)`, `DE 7/4`     | Mode_of_Transport_at_Border     |
| `[19 08]`, `(21)`, `DE 7/14`    | Arrival_Transport_Mean_Identity |
| `[19 10]`, `(21/2)`, `DE 7/15`  | Border_transport_nationality    |

### Customs Offices

| **Codes (Annex B / CDS / SAD)**                    | **Label**           |
| -------------------------------------------------- | ------------------- |
| `[17 02]`, `(50)`, `DE 5/12`                       | Customs_Office_Dep  |
| `[17 01]`, `(29)`, `(53)`, `DE 5/12` *(exit/dest)* | Customs_Office_Dest |

### Customs Documents & References

| **Codes (Annex B / CDS / SAD)**          | **Label**             |
| ---------------------------------------- | --------------------- |
| `[12 01]`, `(40)`, `DE 2/1`              | Previous_Document     |
| `[12 03]`, `(44/1)`, `DE 2/3`            | Additional_Documents  |
| `[12 03]`, `(44/1)`, `DE 2/3`            | Document_Type         |
| `[12 03]`, `[12 04]`, `(44/1)`, `DE 2/3` | Document_Reference_No |

### Commercial & Financial Information

| **Codes (Annex B / CDS / SAD)** | **Label**             |
| ------------------------------- | --------------------- |
| `[14 01]`, `(20)`, `DE 4/1`     | Trade_Term            |
| `[14 05]`, `(22/1)`, `DE 4/10`  | H_Currency            |
| `[14 06]`, `(22/2)`, `DE 4/11`  | H_Total_Price         |
| `[14 06]`, `(22/2)`, `DE 4/11`  | H_Total_Amount        |
| `[14 06]`, `(22/2)`, `DE 4/11`  | Amount                |
| `[99 05]`, `(24)`, `DE 8/5`     | Nature_of_transaction |
| `[14 02]`, `[14 09]`, `[14 17]` | Other_amount          |

### Item Identification, Packing, Classification & Measurements

| **Codes (Annex B / CDS / SAD)**                              | **Label**        |
| ------------------------------------------------------------ | ---------------- |
| `[11 03]`, `(32)`, `DE 1/6`                                  | Item_no          |
| `[18 05]`, `(31/2)`, `DE 6/8`                                | Description      |
| `[18 06]`, `(31/1)`, `DE 6/9`                                | Package_Type     |
| `[18 06]`, `(31/1)`, `DE 6/10`                               | Package_Quantity |
| `[18 06]`, `(31/1)`, `DE 6/11`                               | Shipping_Marks   |
| `[18 09]`, `(33)`, `DE 6/14`, `DE 6/15`, `DE 6/16`, `DE 6/17` | Commodity        |
| `[18 04]`, `(35)`, `DE 6/5`                                  | Gross_Mass       |
| `[18 01]`, `(38)`, `DE 6/1`                                  | Net_Mass         |
| `[99 06]`, `(46)`, `DE 8/6`                                  | Item_price       |
| `[14 05]`, `(22/1)`, `DE 4/10`                               | Currency         |

### Customs Procedures & Miscellaneous

| **Codes (Annex B / CDS / SAD)**                   | **Label**                 |
| ------------------------------------------------- | ------------------------- |
| `[11 09 001]`, `[11 09 002]`, `(37/1)`, `DE 1/10` | Procedure                 |
| `[11 10]`, `(37/2)`, `DE 1/11`                    | Additional_procedure_code |
| `[12 02]`, `[12 04]`, `(44)`, `DE 2/2`            | Other                     |

## Packing List

A **Packing List** is an itemized sheet showing exactly what is inside each box, pallet, or container of a shipment—covering counts, weights, dimensions, and markings—so customs, carriers, and buyers can verify the physical cargo without opening every carton.

### 1. Document & Reference Header

| **Label**    |
| ------------ |
| pl_number    |
| invc_number  |
| order_number |

### 2. Routing, Transport & Marks

| **Label**           |
| ------------------- |
| transport_means     |
| departure_country   |
| destination_country |
| loading_location_id |
| marks_numbers_id    |

### 3. Shipment Totals (Header Summary)

| **Label**          |
| ------------------ |
| H-total_packages   |
| H-package_type     |
| H-total_gross_mass |
| H-total_net_mass   |
| H-commodity_code   |
| H-container_number |
| H-preferential     |

### 4. Line-Item Details & Measurements

| **Label**        |
| ---------------- |
| sku              |
| description      |
| E-description    |
| commodity_code   |
| unit             |
| package_type     |
| package_quantity |
| net_mass         |
| gross_mass       |
| tariff_quantity  |
| preferential     |

### 5. Miscellaneous

| **Label** |
| --------- |
| other     |

## Bill of lading / Waybills

A **Bill of Lading (B/L)** is the official shipping document issued by a carrier (shipping line) that acts as three things at once: a **receipt** confirming they loaded your cargo, a **contract** of carriage between shipper and carrier, and a **title of ownership** proving who has the legal right to claim the goods at the destination port.

### 1. Parties Involved (Consignor, Consignee, Notify Party & Agents)

| **Label**               |
| ----------------------- |
| consignor_name          |
| consignor_street        |
| consignor_postcode      |
| consignor_city          |
| consignor_country       |
| consignor_id            |
| consignor_vat           |
| consignee_name          |
| consignee_street        |
| consignee_postcode      |
| consignee_city          |
| consignee_country       |
| consignee_id            |
| consignee_vat           |
| notify_party_name       |
| notify_party_street     |
| notify_party_postcode   |
| notify_party_city       |
| notify_party_country    |
| notify_party_id         |
| notify_party_vat        |
| delivery_agent_name     |
| delivery_agent_street   |
| delivery_agent_postcode |
| delivery_agent_city     |
| delivery_agent_country  |
| delivery_agent_id       |
| delivery_agent_vat      |
| carrier_agent_name      |
| carrier_agent_street    |
| carrier_agent_postcode  |
| carrier_agent_city      |
| carrier_agent_country   |
| carrier_agent_id        |
| carrier_agent_vat       |

### 2. Document & Shipment References

| **Label**       |
| --------------- |
| waybill_number  |
| booking_number  |
| shipment_number |

### 3. Routing, Transport & Ports

| **Label**         |
| ----------------- |
| arrival_date      |
| transport_means   |
| mode_of_transport |
| port_of_loading   |
| port_of_discharge |

### 4. Shipping Conditions & Freight Charges

| **Label**              |
| ---------------------- |
| shipping_condition     |
| freight_term           |
| H-total_freight_amount |
| currency               |

### 5. Cargo, Packaging & Container Summary

| **Label**          |
| ------------------ |
| H-total_packages   |
| H-package_type     |
| H-total_gross_mass |
| H-container_number |
| H-seal_number      |

### 6. Miscellaneous

| **Label** |
| --------- |
| other     |
