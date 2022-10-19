# Order JSON Data



```JSON
{
  "orderId": "OHD0001",
  "customerName": "Rahul Pandey",
  "contactNo": "88XXXXXX63",
  "gender": "M",
  "email": "rahul.pandey@gmail.com",
  "orderDate": "2022/13/02",
  "orderTotal": "1973.0",
  "address": [
    {
      "name": "Hotwax Systems",
      "buildingNo": "80",
      "line1": "Scheme Number 78",
      "line2": "Part II, Vijay Nagar",
      "city": "Indore",
      "state": "Madhya Pradesh",
      "country": "India",
      "postalCode": "452010",
      "addressType": "Office"
    }
  ],
  "orderItems": [
    {
      "itemSeqId": "0001",
      "productId": "RAW_APPLE01",
      "itemTotal": "219"
    },
    {
      "itemSeqId": "0002",
      "productId": "RAW_APPLE02",
      "itemTotal": "700"
    },
    {
      "itemSeqId": "0003",
      "productId": "RAW_APPLE03",
      "itemTotal": "300"
    },
    {
      "itemSeqId": "0001",
      "productId": "RAW_APPLE04",
      "itemTotal": "754"
    }
  ]
}
```
# Order Header

``` JSON
[
    {
        "order_Id": "OHD0001",
        "order_Type_Id": "SALES_ORDER",
        "order_Date": "2022-02-13 09:00:00",
        "priority": "1",
        "entry_Date": "2022-02-13 09:00:00",
        "status_Id": "ORDER_APPROVED",
        "currency_Uom": "USD",
        "origin_Facility_Id": "WebStoreWarehouse",
        "product_Store_Id": "9000",
        "grand_Total": "1973.0"
    }
] 
```
# OrderItem

```JSON
[
    {
        "order_Id": "OHD0001",
        "order_Item_Type_Id": "PRODUCT_ORDER_ITEM",
        "order_Item_Seq_Id": "00001",
        "product_Id": "RAW_APPLE01",
        "quantity": "1.00",
        "unit_Price": "219.0",
        "item_Description": "Raw Apple",
        "status_Id": "ITEM_APPROVED"
    },
    {
        "order_Id": "OHD0001",
        "order_Item_Type_Id": "PRODUCT_ORDER_ITEM",
        "order_Item_Seq_Id": "00002",
        "product_Id": "RAW_APPLE02",
        "quantity": "1.00",
        "unit_Price": "700.0",
        "item_Description": "Raw Apple",
        "status_Id": "ITEM_APPROVED"
    },
    {
        "order_Id": "OHD0001",
        "order_Item_Type_Id": "PRODUCT_ORDER_ITEM",
        "order_Item_Seq_Id": "00003",
        "product_Id": "RAW_APPLE03",
        "quantity": "1.00",
        "unit_Price": "300.0",
        "item_Description": "Raw Apple",
        "status_Id": "ITEM_APPROVED"
    },    {
        "order_Id": "OHD0001",
        "order_Item_Type_Id": "PRODUCT_ORDER_ITEM",
        "order_Item_Seq_Id": "00004",
        "product_Id": "RAW_APPLE04",
        "quantity": "1.00",
        "unit_Price": "754.0",
        "item_Description": "Raw Apple",
        "status_Id": "ITEM_APPROVED"
    }
] 
```
# OrderItemShipGroup

```JSON
[
    {
        "order_Id": "OHD0001",
        "ship_Group_Seq_Id": "00001",
        "shipment_Method_Type_Id": "STANDARD",
        "carrier_Role_Type_Id": "CARRIER",
        "facility_Id": "WebStoreWarehouse",
        "contact_Mech_Id": "9000"
    }
]
```
# OrderContactMech

```JSON
[{
    "orderId":"OHD0001",
    "contactMechPurposeTypeId":"SHIPPING_LOCATION",
    "contactMechId":"10041"
}
{
    "orderId":"OHD0001",
    "contactMechPurposeTypeId":"BILLING_LOCATION",
    "contactMechId":"10042"
}]
```

# OrderRole

```JSON
[{
    "orderId":"OHD0001",
    "partyId":"Company",
    "roleTypeId":"BILL_FROM_VENDOR"
},
{
    "orderId":"OHD0001",
    "partyId":"DEMO",
    "roleTypeId":"BILL_TO_CUSTOMER"
},
{
    "orderId":"OHD0001",
    "partyId":"DEMO",
    "roleTypeId":"SHIP_TO_CUSTOMER"
},
{
    "orderId":"OHD0001",
    "partyId":"DEMO",
    "roleTypeId":"END_USER_CUSTOMER"
},
{
    "orderId":"OHD0001",
    "partyId":"DEMO",
    "roleTypeId":"PLACING_CUSTOMER"
}]
```
# SQL for inserting data into order header entity

```SQL  
INSERT INTO ORDER_HEADER(order_Id,order_Type_Id,order_Date,priority,entry_Date,status_Id,currency_Uom,origin_Facility_Id,product_Store_Id,grand_Total) VALUES ('OHD0001','SALES_ORDER','2022-02-13 09:00:00','1','2022-02-13 09:00:00','ORDER_APPROVED','USD','WebStoreWarehouse','9000',1973.0)
```

# SQL for inserting data into order item entity

```SQL  
INSERT INTO ORDER_ITEM(order_Id,order_Item_Type_Id,order_Item_Seq_Id,product_Id,quantity,unit_Price,item_Description,status_Id) VALUES ('OHD0001','PRODUCT_ORDER_ITEM','00001','RAW_APPLE01',1.00,219.0,'Raw Apple','ITEM_APPROVED')
INSERT INTO ORDER_ITEM(order_Id,order_Item_Type_Id,order_Item_Seq_Id,product_Id,quantity,unit_Price,item_Description,status_Id) VALUES ('WSCO1','PRODUCT_ORDER_ITEM','00002','RAW_APPLE02',1.00,700.0,'Raw Apple','ITEM_APPROVED')
INSERT INTO ORDER_ITEM(order_Id,order_Item_Type_Id,order_Item_Seq_Id,product_Id,quantity,unit_Price,item_Description,status_Id) VALUES ('WSCO1','PRODUCT_ORDER_ITEM','00003','RAW_APPLE03',1.00,300.0,'Raw Apple','ITEM_APPROVED')
INSERT INTO ORDER_ITEM(order_Id,order_Item_Type_Id,order_Item_Seq_Id,product_Id,quantity,unit_Price,item_Description,status_Id) VALUES ('WSCO1','PRODUCT_ORDER_ITEM','00004','RAW_APPLE04',1.00,754.0,'Raw Apple','ITEM_APPROVED')
```
# SQL for inserting data into orderItemShipGroup entity

```SQL
INSERT INTO ORDER_ITEM_SHIP_GROUP(order_Id,ship_Group_Seq_Id,shipment_Method_Type_Id,carrier_Role_Type_Id,facility_Id,contact_Mech_Id) VALUES ('OHD0001','00001','STANDARD','CARRIER','WebStoreWarehouse','9000')
```
# SQL for inserting data into orderContactMech entity 

```SQL  
INSERT INTO ORDER_CONTACT_MECH(order_Id,contact_Mech_Purpose_Type_Id,contact_Mech_Id) VALUES ('OHD0001','ORDER_EMAIL','10041')
INSERT INTO ORDER_CONTACT_MECH(order_Id,contact_Mech_Purpose_Type_Id,contact_Mech_Id) VALUES ('OHD0001','SHIPPING_LOCATION','10042')

```
# SQL for inserting data into orderRole entity

```SQL 
INSERT INTO ORDER_ROLE(order_Id,party_Id,role_Type_Id) VALUES ('OHD0001','COMPANY','BILL_FROM_VENDOR')
INSERT INTO ORDER_ROLE(order_Id,party_Id,role_Type_Id) VALUES ('OHD0001','P0001','BILL_TO_CUSTOMER')
INSERT INTO ORDER_ROLE(order_Id,party_Id,role_Type_Id) VALUES ('OHD0001','P0001','SHIP_TO_CUSTOMER')
INSERT INTO ORDER_ROLE(order_Id,party_Id,role_Type_Id) VALUES ('OHD0001','P0001','END_USER_CUSTOMER')
INSERT INTO ORDER_ROLE(order_Id,party_Id,role_Type_Id) VALUES ('OHD0001','P0001','PLACING_CUSTOMER')
```
