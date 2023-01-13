# General
After creating a user with a password and allowing their web server's IP(s) in the [API settings](https://chat.openai.com/de/admin/jobs-api/api-einstellungen/), the API can be used.

Users and servers can be identified by their internal and external IDs. The internal one is always an integer, the external one can be a string with up to 255 characters.

For servers, the host with the lowest occupancy is automatically determined and selected. When assigning ports, the default port is counted and then added until a free one is found. If multiple IPs are available, the IP with the lowest port occupancy is taken.

The API generally does not delete users and servers. Instead, so-called <a href="/de/rest-api-jobs/">jobs</a> are written to the database, which are then processed one by one via cronjobs.

## Example Code
Data is sent to the API via a POST request. The username, password, action type, and XML string must be sent separately. To avoid problems with firewalls such as mod_security2, the XML string is url- and base64 encoded.

A response is always received, which outputs the errors in case of failure.

### Command

```php
$host = 'wi.domain.tld';
$path = '/api.php';
$user = 'user';
$pwd = 'test123';
$type = 'user';
$postxml = <<<XML
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE users>
<users>
  <action>add</action>
  <identify_by>external_id</identify_by>
  <username></username>
  <external_id>25</external_id>
  <localid></localid>
  <email>test@mail.tld</email>
  <password></password>
  <active>Y</active>
</users>
XML;
```

### Answer

```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE users>
<users>
  <action>add</action>
  <username>generiert</username>
  <external_id>25</external_id>
  <email>test@mail.tld</email>
  <errors></errors>
  <password>generiert</password>
  <active>Y</active>
  <localid>Auto_Increment</localid>
</users>
```


### Send command and evaluate response

```php
<?php
$data = 'pwd='.urlencode($pwd).'&amp;user='.$user.'&amp;xml='.urlencode(base64_encode($postxml)).'&amp;type='.$type;
$useragent=$_SERVER['HTTP_HOST'];
$fp = @fsockopen($host, 80, $errno, $errstr, 30);
$buffer="";
if ($fp) {
  $send = "POST ".$path." HTTP/1.1\r\n";
  $send .= "Host: ".$host."\r\n";
  $send .="User-Agent: $useragent\r\n";
  $send .= "Content-Type: application/x-www-form-urlencoded; charset=utf-8\r\n";
  $send .= "Content-Length: ".strlen($data)."\r\n";
  $send .= "Connection: Close\r\n\r\n";
  $send .= $data;
  fwrite($fp, $send); 
  while (!feof($fp)) {
    $buffer .= fgets($fp, 1024);
  }
  fclose($fp);
}
list($header,$response)=explode("\r\n\r\n",$buffer);
list($xml)=(preg_split("/([\w]{1,}[\r\n]|[\w]{1,}[\r\n][\r\n]|[\r\n][\w]{1,})/",$response,-1,PREG_SPLIT_NO_EMPTY));
```


# User

## General

The post parameter **type** must be **user**.

## Command

```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE users>
<users>
  <action>(add|del|mod|ls)</action>
  <identify_by>(username|external_id|localid)</identify_by>
  <username>optional</username>
  <external_id>optional</external_id>
  <localid>optional</localid>
  <email>optional</email>
  <password>optional</password>
  <active>(Y|N)</active>
  <vname>optional</vname>
  <name>optional</name>
  <phone>optional</phone>
  <handy>optional</handy>
  <fax>optional</fax>
  <city>optional</city>
  <cityn>optional</cityn>
  <street>optional</street>
  <streetn>optional</streetn>
  <salutation>optional</salutation>
  <birthday>optional</birthday>
  <country>ISO-3166 ALPHA-2 Code (optional)</country>
  <fdlpath>optional</fdlpath>
  <mail_backup>optional</mail_backup>
  <mail_gsupdate>optional</mail_gsupdate>
  <mail_securitybreach>optional</mail_securitybreach>
  <mail_serverdown>optional</mail_serverdown>
  <mail_ticket>optional</mail_ticket>
  <mail_vserver>optional</mail_vserver>
</users>
```

## Answer at (add|del|mod)
```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE users>
<users>
  <action>(success|fail)</action>
  <identify_by>(username|external_id|localid)</identify_by>
  <username>optional</username>
  <external_id>optional</external_id>
  <localid>optional</localid>
  <email>optional</email>
  <errors>optional</errors>
  <password>optional</password>
  <active>(Y|N)</active>
  <vname>optional</vname>
  <name>optional</name>
  <phone>optional</phone>
  <handy>optional</handy>
  <fax>optional</fax>
  <city>optional</city>
  <cityn>optional</cityn>
  <street>optional</street>
  <streetn>optional</streetn>
  <salutation>optional</salutation>
  <birthday>optional</birthday>
  <country>ISO-3166 ALPHA-2 Code (optional)</country>
  <fdlpath>optional</fdlpath>
  <mail_backup>optional</mail_backup>
  <mail_gsupdate>optional</mail_gsupdate>
  <mail_securitybreach>optional</mail_securitybreach>
  <mail_serverdown>optional</mail_serverdown>
  <mail_ticket>optional</mail_ticket>
  <mail_vserver>optional</mail_vserver>
</users>
```


## example response at (ls)

```xml
<?xml version=&quot;1.0&quot;?>
<user>
  <userdetails>
    <id>266</id>
    <active>Y</active>
    <cname>user568</cname>
    <name/>
    <vname/>
    <mail>testing@mail.com</mail>
    <phone/>
    <handy/>
    <city/>
    <cityn/>
    <street/>
    <streetn/>
    <usergroup>3</usergroup>
    <externalID>0</externalID>
    <jobPending>N</jobPending>
  </userdetails>
  <gserver>
    <key0>
      <id>201</id>
      <active>N</active>
      <queryUpdatetime/>
      <queryPassword>Y</queryPassword>
      <queryMap></queryMap>
      <queryMaxplayers>0</queryMaxplayers>
      <queryNumplayers>0</queryNumplayers>
      <queryName></queryName>
      <opt1>123</opt1>
      <opt2></opt2>
      <opt3></opt3>
      <opt4></opt4>
      <opt5></opt5>
      <port5>0</port5>
      <serverid>330</serverid>
      <pallowed>N</pallowed>
      <eacallowed>N</eacallowed>
      <protected>N</protected>
      <brandname>Y</brandname>
      <tvenable>N</tvenable>
      <war>N</war>
      <psince/>
      <serverip>1.1.1.1</serverip>
      <port>27015</port>
      <port2>27016</port2>
      <port3>27017</port3>
      <port4>27018</port4>
      <minram>0</minram>
      <maxram>0</maxram>
      <slots>12</slots>
      <taskset>N</taskset>
      <cores></cores>
      <lendserver>N</lendserver>
      <externalID/>
      <jobPending>N</jobPending>
      <shorten>css,cstrike</shorten>
    </key0>
  </gserver>
  <voice/>
  <mysql/>
</user>
```


# Game Server
## General
The `type` post parameter must be `gserver`.

## Adding, Deleting, Editing
Multiple entries can be specified with `shorten` to be installed as Game switch servers.

## Command
When deleting and editing, the `shorten` parameter is optional. If one or more `shorten` are present when editing, new ones will be added. Already installed but not sent will be deleted.

```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE server>
<server>
  <action>(add|del|mod)</action>
  <identify_user_by>(username|user_externalid|user_localid|email)</identify_user_by>
  <identify_server_by>(server_local_id|server_external_id)</identify_server_by>
  <username>optional</username>
  <user_externalid>optional</user_externalid>
  <user_localid>optional</user_localid>
  <shorten>required</shorten>
  <shorten>required</shorten>
  <primary>optional</primary>
  <slots>required</slots>
  <private>(Y|N)</private>
  <server_external_id>optional</server_external_id>
  <server_local_id>optional</server_local_id>
  <active>(Y|N)</active>
  <master_server_id>optional</master_server_id>
  <master_server_external_id>optional</master_server_external_id>
  <taskset>(Y|N)[optional]</taskset>
  <cores>optional [0,1,2,3,4,5,6,7]</cores>
  <eacallowed>(Y|N)[optional]</eacallowed>
  <brandname>(Y|N)[optional]</brandname>
  <tvenable>(Y|N)[optional]</tvenable>
  <pallowed>(Y|N)[optional]</pallowed>
  <opt1>optional</opt1>
  <opt2>optional</opt2>
  <opt3>optional</opt3>
  <opt4>optional</opt4>
  <opt5>optional</opt5>
  <minram>optional</minram>
  <maxram>optional</maxram>
  <initialpassword>optional</initialpassword>
  <installGames>N|P|A (optional)</installGames>
</server>
```


### Answer

The response usually contains all passed parameters. In addition, values ​​generated or determined by the API are returned.

```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE server>
<gserver>
  <action>(success|fail)</action>
  <identify_user_by>(username|user_externalid|user_localid|email)</identify_user_by>
  <identify_server_by>(server_local_id|server_external_id)</identify_server_by>
  <username>optional</username>
  <user_externalid>optional</user_externalid>
  <user_localid>optional</user_localid>
  <shorten>required</shorten>
  <shorten>required</shorten>
  <slots>required</slots>
  <private>(Y|N)</private>
  <server_external_id>optional</server_external_id>
  <server_local_id>optional</server_local_id>
  <active>(Y|N)</active>
  <master_server_id>optional</master_server_id>
  <taskset>(Y|N)[optional]</taskset>
  <cores>optional [0,1,2,3,4,5,6,7]</cores>
  <eacallowed>(Y|N)[optional]</eacallowed>
  <brandname>(Y|N)[optional]</brandname>
  <tvenable>(Y|N)[optional]</tvenable>
  <pallowed>(Y|N)[optional]</pallowed>
  <port>optional</port>
  <port2>optional</port2>
  <port3>optional</port3>
  <port4>optional</port4>
  <port5>optional</port5>
  <opt1>optional</opt1>
  <opt2>optional</opt2>
  <opt3>optional</opt3>
  <opt4>optional</opt4>
  <opt5>optional</opt5>
  <minram>optional</minram>
  <maxram>optional</maxram>
  <hostID>optional</hostID>
  <hostExternalID>optional</hostExternalID>
  <initialpassword>optional</initialpassword>
  <installGames>N|P|A (optional)</installGames>
</gserver>
```

## (Re)start and stop

Game servers can be started and stopped via the API. st means stop. re means (re)starting.

### command

The restart command is short and all parameters are required..

```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE server>
<server>
  <action>gs</action>
  <restart>(st|re)</restart>
  <identify_server_by>(server_local_id|server_external_id)</identify_server_by>
  <server_external_id>optional</server_external_id>
  <server_local_id>optional</server_local_id>
</server>
```

### Answer
The answer is the same as for adding, deleting and editing

## List master servers

### command

In order to display the entered master servers including occupancy, send the following:

```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE server>
<server>
  <action>ls</action>
</server>
```

### Answer

As an answer you get a list like e.g.

```xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE gserver>
<gserver>
  <server>
    <id>123</id>
    <ip>1.1.1.1</ip>
    <altips></altips>
    <maxslots>200</maxslots>
    <maxserver>12</maxserver>
    <freeserver>10</freeserver>
    <installedserver>2</installedserver>
    <leftslots>180</leftslots>
    <installedslots>10</installedslots>
  </server>
  <server>
    <id>12345</id>
    <ip>1.1.1.2</ip>
    <altips></altips>
    <maxslots>120</maxslots>
    <maxserver>12</maxserver>
    <freeserver>10</freeserver>
    <installedserver>2</installedserver>
    <leftslots>100</leftslots>
    <installedslots>10</installedslots>
  </server>
</gserver>
```