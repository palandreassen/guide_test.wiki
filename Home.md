<img src="https://github.com/palandreassen/guide_test/blob/master/logo.bmp"/>
We can access multiple source datasets through the use of ```“union_datasets”``` as seen below.
```
{
    "type": "union_datasets",
    "datasets": ["id-of-dataset1", "id-of-dataset2"],
}
```

If we want to join multiple datasets together through entities with identical values can use the ```“merge”``` type. This will give us entities with data from all the datasets. This way you can for example combine a customer dataset with an order dataset through the ID properties and work with entities that contain both the customer info and that customer’s orders as seen below.

```
  "source": {
    "type": "merge",
    "datasets": ["store-customer c", "store-orders o"],
    "equality": [
          ["eq", "c.id", "o.customer_id"]
    ],
    "identity": "first",
    "version": 2
  }
```

With the ```“equality”``` property of the source we set the joining condition for the merge. The join expression ```["eq", "c.id", "o.customer_id"]``` will combine entities where the id from ```”store-customer”``` matches the ```”customer_id”```from store-orders”``. Our source dataset will after the merge contain entities with data for both the customer and the orders registered to that customer.

You can read about more types of sources and how to use them in the <a href=”https://docs.sesam.io/configuration.html#sources” target=”_blank”>source documentation</a>.
