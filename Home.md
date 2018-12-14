# Welcome to the `ua-tester` wiki!

***


### Directories:

- /bin:
All the source code, when:
  - cmd_print.rb:
  - http_request.rb:
  - save_csv.rb:
  - scan.rb:
  - ua-tester.rb:
  - uactl.rb:
  - utils.rb:

- /config:
The basic template to analysis http response headers and to make http request.

- /doc: The rdoc.

- /signatures:
Some preconfigured files with various user-agent string.

***

### Installation Help:

If you have some problem when try build the gems follow the next steps, making sure that packages below are installed on your system.

> General

If you have some trouble with ruby version present in your system I suggest that you use RVM <http://rvm.io/>

> Debian / Ubuntu
 - unzip
 - ruby language (minimum version 1.9.3)
 - bundler gem
 - build-essential
 - ruby-dev
 - zlib1g-dev
 - patch

> Fedora
 - unzip
 - rubygem-nokogiri
 - nokogiri
 - gcc
 - ruby-devel
 - zlib-devel

***
### Screenshot:

General use.

> Show help.

![ua-tester -h](https://github.com/amenezes/ua-tester/blob/master/images/ua-tester_help.png)

> Possible user-agent restricted by target.

![ua-tester -u <target> (possible blocked ua)](https://github.com/amenezes/ua-tester/blob/master/images/ua-tester_possible_ua_block.png)

> Sucessfull scan target.

![ua-tester -u <target> (sucessfull scan)](https://github.com/amenezes/ua-tester/blob/master/images/ua-tester_sucessfull_scan_png.png)

---

Management of signature files.

> List signature files.

> Enable all signature files.

> Disable all signature files.

> Enable a specific signature file.