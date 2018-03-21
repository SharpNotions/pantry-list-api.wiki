## List length threshold
### Summary
* A list is considered complete when it has 10 items.
* An item requires 3 votes to be added to the list
* Each person can only vote once per item

### DB Schema
* `items_table: id, item_name`
* `votes_table: id, item_id, voter_email?` (append only)
* `list_view: materialized view --> all items with >= 3 votes AND !purchased` 

### Pros & Cons
#### Pros
* Solves the issue of specificity: If Adam adds **pretzels** to the list, but Phill wants **Snyders Pretzels** specifically, then Phill can add **Snyder's Pretezels** to the list and Adam can add his vote to that item, since it's a new item. 
* Relatively simple
* Prevents us from having to specify a reload period. ie. If greg buys 4 out of the 10 items on the list, then he would mark those 4 items as purchased and 4 new items would be added if they have at least 3 votes. We don't have to reset the number of votes each person has. 

#### Cons
* How to deal with removing an item from the list? (Maybe each person has one downvote per item)
* Maybe too simple
* Requires voting record to be public to verify integrity of the system 