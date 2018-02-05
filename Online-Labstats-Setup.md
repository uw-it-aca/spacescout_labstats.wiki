To populate a space's data from Online labstats, you simply need to add the following fields to the space's EI:

"has_online_labstats" : true if this space uses Labstats Cloud

"labstats_customer_id" : The Online Labstats customer ID (UUID)

"labstats_label" : The "Label" field in your online labstats data (String) <- Must be unique on the page!

"labstats_page_id" : The ID for the page you'd like to query (int)