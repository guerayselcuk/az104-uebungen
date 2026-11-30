# Bicep-Übung: Ausgangsdatei

Die Datei `azuredeploy-multi.json` ist der Endstand der ARM-Übung (JSON). Sie enthält:

- den Parameter `PiPCount` (Standardwert 3)
- zwei Variablen: `location` und `publicIPAllocationMethod`
- eine Ressource vom Typ öffentliche IP-Adresse mit `copy`, die PiP1 bis PiP3 anlegt

In der Bicep-Übung laden alle Teilnehmer diese Datei herunter und wandeln sie mit `bicep decompile` in Bicep um.
