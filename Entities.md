## Reference Data
Parent object which contains both reference lists for app to query and populate drop down lists. 

##### Sample Json
```json
{
	"_id" : "5ca7e6dd8f678e0f504c6e48",
	"object_type" : "reference_lists",
	"categories" : [
		{
			"id" : 1,
			"name" : "Baby"
		},
		{
			"id" : 2,
			"name" : "Beer, Wine & Spirits"
		}
	],
	"units" : [
		{
			"id" : 1,
			"long_name" : "Kilograms",
			"short_name" : "Kg"
		},
		{
			"id" : 2,
			"long_name" : "Grams",
			"short_name" : "g"
		}
	]
}
```

### Categories
Simple key value pair of product categories. 

### Measure of units
Metrics of pantry item.

## Product
Master reference data of a single product. It is classified with a product category and a product parent. 

#### Storage Location
Defines a list of locations in which the product can be stored. It storage instructions relative to the storage location. 
Say an apple can either be stored at room temperature which only has a shelf life of 5 days before it goes bad. 
However if its stored in the fridge it can possibly stay fresh 4 times longer than if left at room temperature.  
The average shelf life is a high level estimate for the product and more intelligent figures can be refined at the product placement in a pantry. See Pantry Item entity.

##### Sample Json
```json
{
	"_id" : "5ca7ee758f678e0f504c6e49",
	"product_id" : "7411d2fdcf4648d694af9130ea11562f",
	"object_type" : "product",
	"product_name" : "Granny Smith Apple",
	"product_parent" : "Apple",
	"product_category" : {
		"id" : 13,
		"name" : "Fruits & Vegetables"
	},
	"general_tips" : [
		{
			"weighting" : 100,
			"description" : "Watch our for brown spots"
		},
		{
			"weighting" : 80,
			"description" : "Watch our for brown spots"
		}
	],
	"storage_locations" : [
		{
			"storage_location" : "Room",
			"average_life" : {
				"number" : 10,
				"unit" : "Days"
			},
			"preference" : {
				"name" : "Primary",
				"rank" : 1
			},
			"hany_tip" : [
				{
					"description" : "Keep away from ripe banannas."
				}
			],
			"storage_instructions" : [
				{
					"sequence" : 1,
					"description" : "Place in fruit bowl"
				}
			]
		},
		{
			"storage_location" : "Fridge",
			"average_life" : {
				"number" : 2,
				"unit" : "Weeks"
			},
			"preference" : {
				"name" : "Secondary",
				"rank" : 2
			},
			"general_tips" : "Lasts for ages",
			"storage_instructions" : [
				{
					"sequence" : 1,
					"description" : "Place in fridge"
				}
			]
		}
	]
}
```

## Pantry Item
Links a product to the households pantry (all storage locations). 
Upon adding the product to the household pantry intelligent modelling can drive recommended storage location and estimated expiry date relative to users physical location such as region, seasonality, and weather forecast. 

Such scenarios for storing a banana would differ between NSW and QLD, between winter and summer, and weather forecasts between a hot day tomorrow drastically reducing the expected shelf life. 

```json
{
	"_id" : "5ca7f918d59b290e00e35fec",
	"object_type" : "pantry_item",
	"pantry_id" : "1e68dbd79aac4b31af0d81ad18107621",
	"postcode" : 2100,
	"product" : {
		"id" : "7411d2fdcf4648d694af9130ea11562f",
		"product_name" : "Granny Smith Apple",
		"product_parent" : "Apple"
	},
	"units" : {
		"number" : 4,
		"unit" : "Unit"
	},
	"recommended_storage_location" : {
		"storage_location" : "Fridge",
		"average_life" : {
			"number" : 2,
			"unit" : "Weeks"
		},
		"preference" : {
			"name" : "Secondary",
			"rank" : 2
		},
		"general_tips" : "Lasts for ages",
		"storage_instructions" : [
			{
				"sequence" : 1,
				"description" : "Place in fridge"
			}
		]
	},
	"added" : "14/04/2019",
	"expiry" : "28/04/2019"
}
```

## Disposed Item
This captures the end of a product life as a feedback loop from households. By taking in more parameters from users of the app will help refine the model to better predict the expected expiry of produce. 

```json
{
	"_id" : "5ca81468d59b290e00e35ff3",
	"object_type" : "disposed_item",
	"pantry_id" : "1e68dbd79aac4b31af0d81ad18107621",
	"postcode" : 2100,
	"product" : {
		"id" : "4138d22e315b4ea3aa9591c8fa28dfda",
		"product_name" : "Hass Avocado",
		"product_parent" : "Avocado"
	},
	"units" : {
		"number" : 1,
		"unit" : "Unit"
	},
	"notes" : "Went all mushy.",
	"date" : "15/04/2019"
}
```