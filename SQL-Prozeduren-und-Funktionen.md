# Prozeduren

# Get

## getServer(var varchar(20))

### Parameter

Der Parameter ist der Name des Servers. Dieser ist Maximal 20 Zeichen lang.

### Rückgabe

Es wird der S_key zum passenden Namen zurückgegeben.

## getDienst(var varchar(20))

### Parameter

Der Parameter ist der Name des Dienstes. Dieser ist Maximal 20 Zeichen lang.

### Rückgabe

Es wird der D_key zum passenden Namen zurückgegeben.

## getMeldung(var text)

### Parameter

Der Parameter ist die Meldung (Text).

### Rückgabe

Es wird der Me_key zum passenden Namen zurückgegeben.

## getMailart(var varchar(40))

### Parameter

Der Parameter ist die Bezeichnung. Die Bezeichnung ist Maximal 40 Zeichen lang.

### Rückgabe

Es wird der Me_key zum passenden Namen zurückgegeben.

# Set

## setMailart(var varchar(40))

### Parameter

Der Parameter ist die Bezeichnung der Mailart. Die Bezeichnung ist maximal 40 Zeichen lang.

### Funktion

Es wird eine neue Mailart eingefügt, die automatisch einen Key zugewiesen wird.

## setServer(var varchar(20))

### Parameter

Der Parameter ist der Name des Server. Er ist maximal 20 Zeichen lang.

### Funktion

Es wird eine neuer Server eingefügt, dem automatisch einen Key zugewiesen wird.

## setDienst(var varchar(20))

### Parameter

Der Parameter ist der Name des Dienstes. Er ist maximal 20 Zeichen lang.

### Funktion

Es wird eine neuer Dienst eingefügt, dem automatisch einen Key zugewiesen wird.

## setMeldung(var TEXT, fehler BOOLEAN, verlust BOOLEAN)

### Parameter

Der erste Parameter ist der Text der Meldung. Der zweite Parameter sagt, ob diese Meldung eine Fehlermeldung ist oder nicht. Der dritte Parameter sagt, ob durch die Meldung aussagt, ob die E-Mail verloren gegangen ist oder nicht.

### Funktion

Es wird eine neue Meldung eingefügt, der automatisch einen Key zugewiesen wird.

## setRelation(M BIGINT, Me INT, D INT, S INT,qeued VARCHAR(10), _time TIMESTAMP)

### Parameter

Die ersten 4 Parameter sind die verschiedenen Keys, ab ihren Namen sollte man schon erkennen um welcher Key gemeint ist. Der fünfte Parameter ist der Code, der vom Server der Mail zugeteilt wird. Der letzte Parameter ist die Uhrzeit, um die die Meldung gespeichert wurde.

### Funktion

Es wird ein neuer Datensatz eingefügt.

## setMail(MA SMALLINT, kb DOUBLE, hit DOUBLE, absend VARCHAR(50), empfang VARCHAR(50))

### Parameter

Der erste Parameter ist der Key der Mailart. Der zweite Parameter ist die größe der Mail in KB. Der vierte Parameter sind die Hit-Points. Die letzten beiden Parameter sind zu einem der Absender der Mail und zum anderen der Empfänger der Mail. Beide können nur maximal 50 Zeichen lang sein.

### Funktion

Es wird ein neue E-Mail eingefügt.