VLAN    Nom	              Réseau	        Passerelle	     Usage
10	    Admin	          192.168.10.0/24	192.168.10.1	PC du technicien IT
20	    Employés	      192.168.20.0/24	192.168.20.1	PC des 15 employés, imprimante
30	    Serveurs	      192.168.30.0/24	192.168.30.1	Serveur web, serveur de tickets
99	    Invités	          192.168.99.0/24	192.168.99.1	Wifi visiteurs 




De	                Vers	                                     Autorisé ?
Admin	            Tout	                                    ✅ Oui
Employés	        Serveurs (web et tickets uniquement)	    ✅ Oui
Employés	        Admin	                                    ❌ Non
Invités	            Internet uniquement                       	✅ Oui
Invités	            Employés, Serveurs, Admin	                ❌ Non
Serveurs	        Internet (mises à jour)	                    ✅ Oui