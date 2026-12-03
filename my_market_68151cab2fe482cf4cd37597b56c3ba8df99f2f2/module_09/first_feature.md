# 🥇 My first feature

Open page 2 first: your feature's page starts there, with its list and its proof.

[🤝 Take it](#)
{: .button #take }
```python
listing = button.page.my_list.row
if not listing.taken_by:
    listing.taken_by = button.me()
```
{: .onclick }

[🤝 Take it](#)
{: .button #take }
```python
listing = self.page.my_list.row
original = listing.taken_by
# simulate a second take attempt
if not listing.taken_by:
listing.taken_by = self.page.take.me()
assert listing.taken_by == original, "Listing should keep its first taker"
:::
listing = button.page.my_list.row
if not listing.taken_by:
    listing.taken_by = button.me()
```
{: .onclick }