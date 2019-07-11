The project has been divided into 2 APIs :-

1. Markup API : creates the markup
2. Rule API : creates rule for each concept (what tag and attributes a concept can have)

Assumptions/Limitations :

1. Each concept can have at most 1 tag (with attributes) associated with it.
2. There is no option to update rules. However, on posting the same concept with new tag (using Rule API), previous concept gets updated with new tag.
3. There is no option to delete a rule. 


