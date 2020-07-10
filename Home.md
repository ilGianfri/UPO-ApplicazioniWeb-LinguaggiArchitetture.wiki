# JobScheduler wiki

Il progetto è stato realizzato usando ASP.NET Core & Blazor Server. La soluzione è divisa in tre progetti:
- **JobScheduler**: Questo progetto contiene la logica per il Master. Implementa una web app e delle API protette tramite JWT. La documentazione per le API è presente all’indirizzo /swagger.
- **JobScheduler.Shared**: È un progetto condiviso usato per condividere i modelli fra master e slave.
- **JobScheduler.Slave**: Implementazione dello slave che contiene un set limitato di API per la ricezione di comandi da parte del master. Gli indirizzi IP autorizzati sono limitati tramite un middleware che consente solamente indirizzi IP locali.

## Istruzioni per il setup iniziale
1.	Creare una migrazione (Add-Migration CreateDB) e applicarla al database (Update-Database).
2.	All’avvio del master:
- Un account admin verrà creato, le credenziali sono:
  - email/username: admin@jobscheduler.com
  - password (case sensitive): P@ssW0rd123
- Due nodi rappresentanti il master e lo slave verranno creati. Di default entrambi avranno come indirizzo IP localhost e una porta di default. 
3.	Effettuare il login tramite le credenziali fornite dopodiché:
 - Un gruppo nella pagina “Groups”
 - Aggiungere i nodi esistenti ad un gruppo tramite il tasto “Edit” nella pagina “Nodes”
 - Creare un Job tramite il tasto “Create Job” nella pagina “Jobs”
 -
