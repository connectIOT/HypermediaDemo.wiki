## MachineHypermediaToolkit Background
Reference implementation and demonstration system for the machine hypermedia interface

Based on the Hypermedia Collection described in the IETF CoRE Interfaces draft https://datatracker.ietf.org/doc/draft-ietf-core-interfaces/

Following the article at http://iot-datamodels.blogspot.com/2015/10/hypermedia-design-for-machine-interfaces.html

## 1. Installation 
### Create a working directory and install the tools with the following:

git clone https://github.com/connectIOT/MachineHypermediaToolkit

cd MachineHypermedia Toolkit

### If you want to use virtualenv:

virtualenv --no-site-packages venv/

source venv/bin/activate

python setup.py develop

### Otherwise:

(sudo) python setup.py install

## Demonstration of stepwise discovery using a semantic filter driving a HATEOAS state machine 
The following command will create a Thing Object Model (TOM) in your local instance and populate it by discovering remote resources on a pre-hosted test server. The demo will then set the value of a resource model in the TOM to simulate interacting with the remote resource using the Web of Things property abstraction (get/set).

The command:

python MachineHypermediaToolkit/test/ThingObjectModel.py

will run the TOM module self-test, which currently uses a test template to discover and label resources starting at 
http://162.243.62.216:8000/index/

The current discovery URI will be displayed along with created nodes from discovered resources. Finally, a resource node in the TOM which represents a modeled Property is interacted with using it's discovery label and the Property methods get and set. The state of the server is updated when the TOM is updated on set(), and the TOM is updated when the server is read on get().

## Test server and client
Test using these 2 commands. Start a local instance of the server, then run the Resource Constructor self-test, which creates and inspects a set of resources on the server:

python MachineHypermediaToolkit/test/StartLocalServer.py

### or to run the server in the background:

nohup python MachineHypermediaToolkit/test/StartLocalServer.py &

this test client creates a set of resources, reads them back. and exits:

python MachineHypermediaToolkit/model/ResourceConstructor.py