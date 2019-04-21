Show Profile url visit history.
```bash
python infornito.py history --profile 2
```
```
[18] https://www.google.com/ ( 2019-03-27 11:15:18 )
[19] https://yahoo.com/# ( 2018-10-31 12:23:25 )
[22] https://instagram.com/ ( 2018-11-07 17:06:48 )
[27] http://facebook.com/home.php ( 2018-10-24 13:45:21 )

[Total visit] URL ( Last Visit )
----------------- Summary ----------------
Total url : 4
```
You can filter outputs by --filter argument to find something you looking for, for example :
```bash
python infornito.py history --profile 2 --filter domain=target.com --filter filetype=pdf --filter protocols=https --filter port=4880
```
```
[12] https://www.target.com:4880/documents/secret.pdf ( 2019-03-27 11:15:18 )
```
### Filter histories
- Domain : filter domain name (--filter domain=target.com)
- Port : filter port number (--filter port=4880,3329)
- File Type : filter file extension (--filter filetype=exe,pdf)
- TLD : filter domain tld (--filter tld=com,us)
- Admin Panels : filter all urls related to admin area (--filter adminpanels)
- IP
  - filter ip urls (--filter ip)
  - filter lan ip address range (--filter ip=lan)
  - filter specific ip address (--filter ip=10.10.20.240)
- Protocol : filter urls with specific protocol (--filter protocol=https)
- Wordpress : filter wordpress websites (--filter wordpress)
- Regex : filter urls by regular expression (--filter "regex=yahoo\.*")
- Sql injection : filter urls with sql injection attack pattern (--filter sqli)
- LFI : filter urls with local file inclusion attack pattern (--filter lfi)
- XSS : filter urls with cross site scripting attack pattern (--filter xss)
### Export histories
Export histories to csv file.
```bash
python infornito.py history --profile 2 --export csv --to ~/Desktop/export
```