```mermaid
---
config:
  layout: elk
  look: classic
  theme: neutral
---
erDiagram
	direction LR
	users {
		INTEGER id PK ""  
		VARCHAR email  ""  
		VARCHAR nickname  ""  
		VARCHAR hashedpassword  ""  
	}
	accountbooks {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		DATE date  ""  
		VARCHAR category  ""  
		TEXT description  ""  
		FLOAT amount  ""  
		VARCHAR method  ""  
	}
	assets {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		DATE date  ""  
		INTEGER totalassets  ""  
		INTEGER realestate  ""  
		INTEGER loans  ""  
		INTEGER depositscash  ""  
		INTEGER otherassets  ""  
	}
	chatbotmessage {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		VARCHAR messageid  ""  
		TEXT question  ""  
		TEXT answer  ""  
		DATETIME createdat  ""  
	}
	chatbotsetting {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		TEXT systemprompt  ""  
		FLOAT temperature  ""  
		FLOAT topp  ""  
	}
	errorreports {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		TEXT message  ""  
		DATETIME createdat  ""  
	}
	expenses {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		DATE date  ""  
		INTEGER totalexpense  ""  
		INTEGER food  ""  
		INTEGER shopping  ""  
		INTEGER transportation  ""  
		INTEGER housingmaintenance  ""  
		INTEGER cultureleisure  ""  
		INTEGER householdgoods  ""  
		INTEGER other  ""  
	}
	fpa {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		DATE snapshotdate  ""  
		FLOAT assetstotal  ""  
		FLOAT debtstotal  ""  
		FLOAT networth  ""  
		TEXT detailjson  ""  
	}
	fpti {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		VARCHAR postid  ""  
		VARCHAR title  ""  
		TEXT answersjson  ""  
		TEXT resultjson  ""  
		DATETIME createdat  ""  
		DATETIME updatedat  ""  
	}
	fsdsetting {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		VARCHAR goalname  ""  
		FLOAT targetamount  ""  
		DATE targetdate  ""  
		FLOAT monthlysaving  ""  
	}
	goals {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		VARCHAR goaltype  ""  
		VARCHAR period  ""  
		INTEGER year  ""  
		INTEGER month  ""  
		VARCHAR category  ""  
		INTEGER targetamount  ""  
	}
	incomes {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		DATE date  ""  
		INTEGER totalincome  ""  
		INTEGER salary  ""  
		INTEGER investmentincome  ""  
		INTEGER sideincome  ""  
	}
	patternsetting {
		INTEGER id PK ""  
		INTEGER userid FK ""  
		FLOAT monthlybudget  ""  
		TEXT rulesjson  ""  
	}
	users||--o{accountbooks:"userid"
	users||--o{assets:"userid"
	users||--o{chatbotmessage:"userid"
	users||--o{chatbotsetting:"userid"
	users||--o{errorreports:"userid"
	users||--o{expenses:"userid"
	users||--o{fpa:"userid"
	users||--o{fpti:"userid"
	users||--o{fsdsetting:"userid"
	users||--o{goals:"userid"
	users||--o{incomes:"userid"
	users||--o{patternsetting:"userid"

```