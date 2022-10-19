# Order data json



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

``` 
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
] ```