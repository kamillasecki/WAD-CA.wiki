**<<21/10/2015>>**

Finally I managed to get a code to display the table of funds:

`          fundNum = manager[i].children.length;`

          for (j = 0; j < fundNum; j++) {
          table = table + "<tr><td>" + manager[i].getAttribute("name") +
              "</td><td>" +
              manager[i].children.item(j).getAttribute("code") + "</td><td>" +
              manager[i].children.item(j).getElementsByTagName("fname")[0].childNodes[0].nodeValue +
              "</td></tr>";`
Following the same i have added dropdown box above the table and populated it with manager's names.
together with simple if formula this is now filtering the table like a charm.

[DONE]Next step is to transform the table so the Manager is not displayed in each row but in one merged row on top of all funds it contains.[/DONE]

Following that I will start working on displaying pricing info from Security_pricingdata.xml

It he same time we can start working on facility to add new manager to xml file and then to add fund to the manager.


**<<21/10/2015>>**
Kamil: Added merged manager name headings to the table which are clickable and will extend manager's funds.
