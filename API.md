Die API hat zwei Endpunkte. Mit dem ersten kann man XML-Dokumente im EAD(DDB) Standard hochladen, mit der zweiten die in dem XML-Dokument beschriebenen Medien.

Der verwendete auth wird vom Betreiber von unser-stadtarchiv in der Software hinterlegt und muss bei beiden Endpunkten mitgesendet werden.

## /api/ead-ddb/push-data?auth=XXX

Um die XML-Datei hochzuladen, wird sie als Data-Part eines HTTP POST Requests gesendet. Der Content-Type des HTTP-Requests ist entsprechend `Content-Type': 'text/xml`.

Die XML-Datei muss den [EAD(DDB)-Standards](https://www.landesarchiv-bw.de/web/55577) genügen. Alle Medien, welche mit dem zweiten Endpunkt hochgeladen werden sollen, müssen in der EAD(DDB)-XML referenziert werden.

Der Endpunkt antwortet eine einfache XML-Antwort, der Status und eine erklärende Beschreibung zurückgebenen werden.

## /api/ead-ddb/push-file?xxx=XXX

Um die Medien-Datei mitsamt einiger Meta-Informationen hochzuladen, werden beide in ein Multipart-POST-Request zusammengefasst. Folgende Felder werden im Daten-Feld erwartet:

* `document_uid`: die Unique ID des Dokuments
* `name`: Name der Datei (falls vorhanden)
* `fileName`: der Dateiname, wie er auch in der EAD(DDB)-XML verwendet wurde
* `mimeType`: der Mimetype der Datei (z.B. `image/tiff`
* `sha1Checksum`: eine SHA1-Checksum der Datei,
* `size`: die Größe der Datei in Bytes

Als Datei-Part des Requests wird mit dem Namen `file` die Datei hochgeladen. Falls mehrere Versionen derselben Datei existieren, wird die Datei hochgeladen, welche die beste Qualität und Auflösung hat.

