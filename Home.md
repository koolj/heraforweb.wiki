Welcome to the heraforweb wiki!

## Keyword reference:

### Just sleep:

* `sel_sleep | <milisecond> |`
* Store the variable to apply the loop for…endfor
* `store | <variable_name> | <value_to_store> |`
* `for | <var_first_step> | <var_step> |  <var_total_step> | endfor`

### To click:
* `sel_XPATHclick | <html_xpath> |`
* `sel_IDclick | <html_id> |sel_MENUclick | <submenu_name> |<menu_item_name> |`
* `sel_LINKclick | <link_name> |`
* `sel_CSSclick`
* `sel_NAMEclick`

### Get data from EXCEL, need “CSV read” first:
* `sel_CSVread | <fileExcel_name> |`
* `sel_CSVsetText | < html_id> | <data_EXCELfile_name>$<column_number>, |`
* (Note that it needs sel_CSVread, before apply: sel_CSVsetText, then for..endfor. Refer file: “test_loadExcel_data_sample.xls”)
* `sel_CSVXPATHsetText`
* `sel_CSVCSSsetText`
* `sel_CSVNAMEsetText`

### Add text to textbox
* `sel_XPATHsendkey | <html_xpath> |<value_to_send>|sel_IDsendkey | <html_id> |<value_to_send>|`
* `sel_NAMEsendkey`
* `sel_CSSsendkey`

##Ramdom:
* `sel_XPATHsendkey_ran | <html_xpath> |<value_to_send>|(random value)_ <value_to_send>|`
* `sel_NAMEsendkey_ran`
* `sel_IDsendkey_ran`
* `sel_CSSsendkey_ran`
* set keep same random, or randomly
* `sel_randomkeep (same random value)`
* `sel_randomend (randomly)`


### Get value from combobox, checkbox, option:
* `sel_CSVcomboboxbynamevalue | < html_name> | <data_EXCELfile_name> <column_number>|`
* `sel_comboboxbycsstext  | < html_css> | <value>|`
* `sel_comboboxbyxpathtext | < html_xpath> | <value>|`
* `sel_comboboxbynamevalue | < html_name> | <value>|`


### Compare text
* `sel_XPATHtextvalidate |<html_xpath>| <value_to_validate>|`
* `sel_IDtextvalidate | <html_id> |<value_to_validate>|`
* `sel_CSVtextvalidateCSS | < html_css> | <data_EXCELfile_name>$<column_number>, |`
* `sel_NAMEtextvalidate`
* `sel_CSStextvalidate`

### Take photo and compare img:
* `sel_screenshotC | <img_name> |`
* `sel_screenshotX | <img_name> in looping |`
* `sel_compareimg | <img1_path>.png|<img2_path>.png|`

### Get and compare property CSS from a node:
* `sel_getprob |<id_name>|<id_CSSproperty>|<id_CSSexpectation_value>|`

### Keys for wait:
* `sel_eXwaitforXPATH | <time_for_waiting> | <xpath_to_wait> |`
* `sel_eXwaitforID | <time_for_waiting> | <id_to_wait> |`
* `sel_iMwaitforXPATH | <time_for_waiting> |  <site_address_to_load> | <xpath_to_wait> |`
* `sel_iMwaitforID | <time_for_waiting> |  <site_address _to_load> | <id_to_wait> |`
* `sel_eXwaitforCSSSelector`
* `sel_eXwaitforLinkText`
* `sel_eXwaitforNAME`

##Hit ENTER
* `sel_keyENTERid | <id_name> |`
* `sel_keyENTERname | <name> |`
* `sel_keyENTERcss | <css_link> |`

### Open URL
* `sel_openurl | <url_name> |`
* `sel_gotourl | <part_of_url_name> |`
