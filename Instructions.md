## Instructions and HATEOAS Discovery Tutorial

### Live Demo instance of a light thing with a discovery index. Read-Only access to the demo, please.

[http://104.131.134.13:8000/](http://104.131.134.13:8000/)

The content formats used are application/link-format+json, application/senml+json (draft-01) and application/collection+senml+json.

link-format+json is used for link operations and senml+json is used for data items and form items. collection+senl+json is for constructing or inspecting items and links together as a collection. 

An index has only links but allows adding links with POST and modifying links with PATCH according to [CoRE Resource Directory](https://datatracker.ietf.org/doc/draft-ietf-core-resource-directory/)

For example, you can do: GET http://104.131.134.13:8000/index?rt=thing (accept: application/link-format+json) and get a link to a thing:

  [{"rt": ["light", "thing"], "href": "/light/"}]

Then you can use the relative reference returned to construct the URL for the next step"

GET http://104.131.134.13:8000/light/ (accept: application/link-format+json) and get links to its (subresource) capabilities:

[
  {
    "href": "",
    "rel": [
      "self"
    ]
  },
  {
    "rt": [
      "capability",
      "onoff"
    ],
    "href": "onOff",
    "rel": "sub"
  },
  {
    "rt": [
      "capability",
      "colorhs"
    ],
    "href": "colorHS",
    "rel": "sub"
  },
  {
    "rt": [
      "capability",
      "brightness"
    ],
    "href": "brightness",
    "rel": "sub"
  }
]

Then we can GET http://104.131.134.13:8000/light/onOff/ (accept: application/link-format+json) and receive the following representation which contains links to property subresources and a link which points to a form. The link describes it as a ["form" "item"] {"rt": ["action", "change"], "href": "change", "rel": ["form", "item"]} that can ["change" "action"] the context resource which is type onoff (self link should have the rt=onoff attrval) 

[{"href": "", "rel": ["self"]}, {"rt": ["action", "change"], "href": "change", "rel": ["form", "item"]}, {"rt": ["property", "currentstate"], "href": "currentState", "rel": "sub"}, {"rt": ["property", "targetstate"], "href": "targetState", "rel": "sub"}, {"rt": ["property", "delaytime"], "href": "delayTime", "rel": "sub"}]

If you use the schema, you might know ahead of time that you are looking for a "change" ;-) so you could just ask for it: GET http://104.131.134.13:8000/light/onOff/?rt=change and get the link you are seeking: 

[{"rt": ["action", "change"], "href": "change", "rel": ["form", "item"]}]

So then you GET the form (in SenML content type for now...): GET http://104.131.134.13:8000/light/onOff/change (accept: application/senml+json)

{"bn": "/light/onOff/", "e": [{"fv": {"rel": "action", "href": "actuation", "template": [], "type": ["change", "action"], "method": "POST", "ct": "application/collection+senml+json"}, "n": "change"}]}

The form item retrieved describes *how* to change onoff; which is by performing a method=POST to the resource at href=actuation constructed according to a template (TBD) using the content format ct=application/collection+senml+json

Here is the entire "onOff" resource representation with links and items in collection format. 

{"bn": "/light/onOff/", "e": [{"fv": {"rel": "action", "href": "actuation", "template": [], "type": ["change", "action"], "method": "POST", "ct": "application/collection+senml+json"}, "n": "change"}], "l": [{"href": "", "rel": ["self"]}, {"rt": ["action", "change"], "href": "change", "rel": ["form", "item"]}, {"rt": ["property", "currentstate"], "href": "currentState", "rel": "sub"}, {"rt": ["property", "targetstate"], "href": "targetState", "rel": "sub"}, {"rt": ["property", "delaytime"], "href": "delayTime", "rel": "sub"}]}

There is a meta-catalog example at thingschema.org that has an entry pointing to this index to bootstrap the discovery:

    {
      "href": "http://104.131.134.13:8000/index",
      "rt": "index",
      "ct": ["application/link-format+json", "application/collection+senml+json"]
      "comment": "hypermedia demonstrator discovery"
    }


### Machine Hypermedia Toolkit
The toolkit is written in python and is Apache 2 licenced. It can be downloaded from the github repository at:

[Machine Hypermedia Toolkit source repository and installation instructions]
(https://github.com/connectIOT/MachineHypermediaToolkit)

### Public resource at thingschema.org

There is a public resource for hosting the schema and JSON-LD context files.
[thingschema.org](http://thingschema.org)

The content of thingschema.org is stored at a github repository:
[thingschema-content](https://github.com/thingschema/thingschema-content)

thingschema.org serves a standard JSON-LD context file that can be used by
including "@context": "http://thingschema.org" in your JSON-LD file

In addition there is a WoT interaction model schema and a domain-specific
schema for lighting.

In the examples directory there is a model for an instance of  a light,
and a meta-catalog file with pointers to other resources like IETF Resource
Directories, W3C WoT Thingdescriptions, hypercats, or other discovery 
resources.

Context file: [http://thingschema.org/context.jsonld](http://thingschema.org/context.jsonld)

W3C Interaction Model : [http://thingschema.org/wot.jsonld](http://thingschema.org/wot.jsonld)

Lighting domain model: [http://thingschema.org/light.jsonld](http://thingschema.org/light.jsonld)

Meta-catalog: [http://thingschema.org/examples/catalogs.jsonld](http://thingschema.org/examples/catalogs.jsonld)

Example light model: [http://thingschema.org/examples/lightmodel.jsonld](http://thingschema.org/examples/lightmodel.jsonld)

Example IPSO Smart Object constructor: [http://thingschema.org/examples/IPSO-rm.json](http://thingschema.org/examples/IPSO-rm.json)

The JSON-LD Playground resource can be used to evaluate semantic graphs produced by these schemas and models. For example, to view a triples representation of the lighting model example, paste the URL for the light model example json file: http://thingschema.org/examples/lightmodel.jsonld into the URL box on the JSON-LD Playground page at: http://json-ld.org/playground/ and click the tab for N-Quads and the model is displayed. Note that this is the model for the live example above:

_:b0 <http://www.w3.org/2000/01/rdf-schema#Resource> _:b1 .
_:b0 <http://www.w3.org/2000/01/rdf-schema#Resource> _:b18 .
_:b0 <http://www.w3.org/2000/01/rdf-schema#label> "light" .
_:b1 <http://thingschema.org/name> "light" .
_:b1 <http://thingschema.org/schema#hasCapability> _:b2 .
_:b1 <http://thingschema.org/schema#hasCapability> _:b7 .
_:b1 <http://thingschema.org/schema#hasCapability> _:b9 .
_:b1 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/light> .
_:b10 <http://thingschema.org/name> "change" .
_:b10 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/change> .
_:b11 <http://thingschema.org/name> "move" .
_:b11 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/move> .
_:b12 <http://thingschema.org/name> "step" .
_:b12 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/step> .
_:b13 <http://thingschema.org/name> "currentBrightness" .
_:b13 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/currentbrightness> .
_:b14 <http://thingschema.org/name> "targetBrightness" .
_:b14 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/targetbrightness> .
_:b15 <http://thingschema.org/name> "moveBrightness" .
_:b15 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/movebrightness> .
_:b16 <http://thingschema.org/name> "stepBrightness" .
_:b16 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/stepbrightness> .
_:b17 <http://thingschema.org/name> "transitionTime" .
_:b17 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/transitiontime> .
_:b18 <http://thingschema.org/name> "index" .
_:b18 <http://thingschema.org/schema#hasLink> _:b19 .
_:b18 <http://thingschema.org/schema#hasLink> _:b20 .
_:b18 <http://thingschema.org/schema#hasLink> _:b21 .
_:b18 <http://thingschema.org/schema#hasLink> _:b22 .
_:b18 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/index> .
_:b19 <http://thingschema.org/schema#href> "/light" .
_:b2 <http://thingschema.org/name> "onOff" .
_:b2 <http://thingschema.org/schema#hasAction> _:b3 .
_:b2 <http://thingschema.org/schema#hasProperty> _:b4 .
_:b2 <http://thingschema.org/schema#hasProperty> _:b5 .
_:b2 <http://thingschema.org/schema#hasProperty> _:b6 .
_:b2 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/onoff> .
_:b20 <http://thingschema.org/schema#href> "/light/onOff" .
_:b21 <http://thingschema.org/schema#href> "/light/brightness" .
_:b22 <http://thingschema.org/schema#href> "/light/colorHS" .
_:b3 <http://thingschema.org/name> "change" .
_:b3 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/change> .
_:b4 <http://thingschema.org/name> "currentState" .
_:b4 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/currentstate> .
_:b5 <http://thingschema.org/name> "targetState" .
_:b5 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/targetstate> .
_:b6 <http://thingschema.org/name> "delayTime" .
_:b6 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/delaytime> .
_:b7 <http://thingschema.org/name> "colorHS" .
_:b7 <http://thingschema.org/schema#hasAction> _:b8 .
_:b7 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/colorhs> .
_:b8 <http://thingschema.org/name> "change" .
_:b8 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/change> .
_:b9 <http://thingschema.org/name> "brightness" .
_:b9 <http://thingschema.org/schema#hasAction> _:b10 .
_:b9 <http://thingschema.org/schema#hasAction> _:b11 .
_:b9 <http://thingschema.org/schema#hasAction> _:b12 .
_:b9 <http://thingschema.org/schema#hasProperty> _:b13 .
_:b9 <http://thingschema.org/schema#hasProperty> _:b14 .
_:b9 <http://thingschema.org/schema#hasProperty> _:b15 .
_:b9 <http://thingschema.org/schema#hasProperty> _:b16 .
_:b9 <http://thingschema.org/schema#hasProperty> _:b17 .
_:b9 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://thingschema.org/brightness> .


[(Home)](https://github.com/connectIOT/HypermediaDemo/wiki)