Mit dem Voice-Agenten fügen Sie Ihrem Workflow den Versand einer Textnachricht hinzu, die
der Zielgruppe als Anruf zugestellt und vorgelesen wird.

#### Installation

Detaillierte Installationsanweisungen finden Sie
im [Voice-Agent-Repository](https://github.com/sms77io/active-workflow-voice/blob/master/README.md).

#### Einstellungsmöglichkeiten

<dl>
<dt>from</dt>
<dd>Absenderkennung: Nur verifizierte Absenderkennungen, eine Ihrer virtuellen [Inboundnummern](https://www.sms77.io/de/produkte/sms-empfang/) oder eine unserer geteilten virtuellen Rufnummern verwenden – <b>optional</b>.</dd>

<dt>to</dt>
<dd>Empfängernummer, möglich sind Nummern und Adressbucheinträge (nur Kontakte, keine Gruppen). Derzeit nur ein Empfänger je Aufruf möglich – <b>erforderlich</b>.</dd>

<dt>text</dt>
<dd>Textnachricht, die vorgelesen werden soll oder XML-Daten, nicht mehr als 10.000 Zeichen – <b>erforderlich</b>.</dd>

<dt>xml</dt>
<dd>Gibt an, ob die Variable `text` reiner Text ist, der vorgelesen werden soll, oder ein XML-Format ist – <b>optional (true/false)</b>.</dd>
</dl>

### Support

Brauchen Sie Hilfe bei der Installation oder Nutzung unseres
ActiveWorkflow-Agenten? [Kontaktieren Sie uns](mailto:support@sms77.io)!
