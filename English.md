ActiveWorkflow is an automation platform on which different agents are combined in
workflows. In this document you will find documentation for our ActiveWorkflow voice
agent.

# Function

Use the voice agent to add sending a text message to your workflow, which is delivered to
the recipients as a call and then read out.

## Installation

Please find detailed installation instructions in
the [repository overview](https://github.com/sms77io/active-workflow-voice/blob/master/README.md)

### Setting options

`from` Sender ID. Use only verified sender IDs, one of your
virtual [inbound numbers](https://www.sms77.io/en/products/inbound-sms/) or one of our
shared virtual numbers

`to` Recipient number, only numbers and address book entries are allowed (contacts only,
no groups). It is currently not possible to call more than one recipient per request.

`text` Enter text message to be read out, or XML data, not more than 10,000 characters

`xml` _true_ or _false_ Specifies whether the variable

`text` is plain text to be read aloud or an XML format.

#### Support

Need help installing or using our ActiveWorkflow voice
agent? [Contact us](mailto:support@sms77.io)!
