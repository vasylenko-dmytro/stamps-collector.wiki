
![image](https://github.com/vasylenko-dmytro/stamps-collector/assets/77116822/5a171133-bca3-41f5-9106-cab0f8c3e7b1)


The most important table in this section is the `item` table. This is where we’ll store details related to any and all items that could be a part of a collection.  
For each item, we’ll store:  
`item_name` – The name used to designate that item. This attribute would contain the value "Tryzub".  
`item_year` – The year when this item was issued for the first time.  
`item_date` – The date when this item was issued for the first time.  
`series_id` – A reference to the series the item belongs to. Series refers to a set of items that were issued together with different denominations.  
`series_no` – The ordinal number of that item its series, if any.  
`denomination` – The denomination, if any, used on that item. This value is in text format e.g. "3,00 крб.", "1,50 гривні", "W", "F+7", etc.  
`image_link` – A link to an image of that item in mint condition.  
`circulation` - The count of printing run copies.  
`description` – An additional description, in free textual format.

We have already mentioned two dictionaries used to describe items, the `author` dictionary and the `series` dictionary.  
Both of them contain a primary key and a name attribute that we’ll use to uniquely denote the author or the series.

The `category` table contains a list of the categories used to differentiate properties. We could use "type" and "perforation" as categories. Each category is UNIQUELY defined by its `name`.

Each category will have one or more properties.  
For the "type" category, properties could include "Commemorative Stamp", "Sheet Stamp",	"Definitive Stamp", "Personalized Stamp", "First Day Cover" and "Postmark".  
For the "perforation" category, properties could include "imperforated" and "perf 7". A list of all such properties is stored in the property table.  
For each record, we’ll store the UNIQUE combination of `name` – `category_id` and an additional `description`, if needed.

We will need to assign properties to each item. We’ll use the `has_property` table for this.  
It stores the UNIQUE pair of IDs referencing the `item` and the `property` tables and `details` attribute could be used to store any additional descriptive information.

The last table in this subject area is the `related_item` table. We have already described one type of relationship, the one between items and series. But what if some items are not part of the same series, it would be great if we could store these relations, and we do in this table. We’ll store the UNIQUE `item_id_1` – `item_id_2` pair and a textual `description` that describes the relationship.
