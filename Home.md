Welcome to the node-red-contrib-mimic wiki!

## 1 INSTALL MIMIC MODULE

To install mimic module run:

  npm install node-red-contrib-mimic

**Note: Mimic module uses xmlhttprequest.**

**Note: On Linux, make sure you download and extract 'node-red-contrib-mimic' on your local system.
Then run the 'nmp install ...' command with the absolute path of the extracted
'node-red-contrib-mimic'.**

## 2 HOW TO USE MIMIC MODULE

After you have installed MIMIC module you will see a new category is added in 
the node palette named as "MIMIC".
The new category will contain four nodes
- ServerURL
- mimic
- agent
- valuespace

To use the node, 
- drag and drop the node on into the workspace
- double click the node to bring up the edit dialog box
- enter values for the available parameter in the fields
- click Ok to close the edit dialog
- then click the deploy button to deploy it on the server

Usage for individual node type is described below. 

### 2.1 ServerURL Node

Usage : Node to register MIMIC API - Server URL.

This node is used to set the URL of the MIMIC JSAPI Server you intend to 
communicate with.

![](https://github.com/gambitcomminc/node-red-contrib-mimic/blob/master/ServerURL_node.png)

The syntax of the URL is "http://ip-address:port" .
The Server URL text field has a default value "http://127.0.0.1:8080" that you 
can modify as required.

![](https://github.com/gambitcomminc/node-red-contrib-mimic/blob/master/ServerURL_Edit.png)

### 2.2 mimic Node :- 
Usage : Node to invoke MIMIC API - global management functions.
See 2.5 for more details.

### 2.3 agent Node :- 
Usage : Node to invoke MIMIC API - agent management functions.
See 2.5 for more details.

### 2.4 valuespace Node :- 
Usage : Node to invoke MIMIC API - agent value space management functions.
See 2.5 for more details.

### 2.5 The nodes "mimic", "agent" and "valuespace" share following properties.

This node edit dialog presents a list of functions as "Invoke" drop-down list. 

On selecting a function in the drop-down list, the edit dialog will change as 
below. Certain functions take no parameters, while many functions expects one or
 
more parameters.

If a functions takes runtime parameters, additional text fields will appear in 
the edit dialog on selecting a function. The field label indicates the name of 
parameter accepted by the selected function. The help text below will describe 
the data-type of value expected for each of the parameter. 

If the parameter values are derived at runtime in flow, parameters can be passed
 
to the node dynamically as payload in the incomming message.

To dynamically pass the parameter to this function node, use 'msg.payload' as 
shown below:
  
	msg.payload.<parameter> = <value>;

	OR 

	msg.payload = {'<parameter>' : <value>};

See examples below for better understanding.

## 2.6 EXAMPLE

### 2.6.1 Function 'set_mibs' in 'agent' node

The set_mibs function in agent node requires two parameters:
	'agentNo' of data-type 'number'
	'values' of data-type 'array of string'

To dynamically pass parameters to agent->set_mibs function, use 'msg.payload' as
 
shown below:

msg.payload.agentNo = 1;
msg.payload.values = 
	[
	"sim-10.1.120.142.random,RFC-1213-MIB,1", 
	"sim-10.1.120.142.random,SNMPv2-MIB,1"
	];

OR

msg.payload = {
	'agentNo' : 1, 
	'values' : [
		'sim-10.1.120.142.random,RFC-1213-MIB,1',
		'sim-10.1.120.142.random,SNMPv2-MIB,1'
		]
	};

Note: When formatting array type values, use JSON rules for data types.
i.e. 'array of string' is formatted as ['one','two','three'] and 'array of 
number' is formatted as [1,2,3]

![](https://github.com/gambitcomminc/node-red-contrib-mimic/blob/master/set_mibs.png)

### 2.6.2 Function 'set_log' in 'mimic' node
	  
The set_log function in mimic node requires only one parameters:
	'logfile' of data-type 'string'

To dynamically pass parameters to mimic->set_log function, use 'msg.payload' as 

shown below:

msg.payload.logfile = "myLogName";

OR

msg.payload = {'logfile' : 'myLogName'};

![](https://github.com/gambitcomminc/node-red-contrib-mimic/blob/master/set_log.png)

See accompaning images for illustrations.
