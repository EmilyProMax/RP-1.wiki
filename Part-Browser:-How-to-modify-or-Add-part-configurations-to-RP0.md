Part Browser is included in the source of the project and is a browser based JSON interpreter and converter.

It can automatically create the full set of RP-0 configs for all things related to TREE, ECM and costs.

After installing and loading up the [http://localhost:5000/dashboard](http://localhost:5000/dashboard)  you can sort and find the part you want to modify or add a new part.  Select either the "Edit" on the part or the "Add New Part" UI buttons.

![In browser (chrome)](https://cdn.discordapp.com/attachments/329685702247841792/528956010375675914/unknown.png)

Warning selecting a large number of part fields from the selection dropdown will slow the page to a crawl and at ~500 setting will make it appear to be locked up for a while.
 ![view number drop down](https://cdn.discordapp.com/attachments/329685702247841792/528956941104578563/unknown.png)

![add part](https://media.discordapp.net/attachments/329685702247841792/528943592979562506/unknown.png?width=382&height=563)

After queing an entry  you will need to commit the changes to the JSON files or else they will be lost.

 ![que up an entry](https://cdn.discordapp.com/attachments/329685702247841792/528958601981591553/unknown.png)

Once you are finished editing the parts you need to edit, Generate the configs and test them.  Then after successful testing submit the changed JSON files in your PR.  

