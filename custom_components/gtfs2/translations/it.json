{
  "config": {
    "step": {
      "user": {
        "menu_options": {
          "start_end": "Crea orario sulle fermate di partenza/arrivo",
          "local_stops": "Partenze programmate sulle fermate nelle vicinanze",
          "source": "Configura una nuova fonte dati",
          "remove": "Rimuovi una fonte dati esistente, es. per liberare spazio"
        },
        "description": "Seleziona la tua scelta [(docu)]({docu_menu_options})"
      },
      "start_end": {
        "data": {
          "file": "Seleziona fonte"
        },
        "description": "Seleziona tra le fonti esistenti nella cartella gtfs2 [(docu)]({docu_select_source})"
      },
      "local_stops": {
        "data": {
          "file": "Seleziona fonte",
          "device_tracker_id": "Oggetto/Persona da usare per lat/lon",
          "name": "Nome del sensore"
        },
        "description": "Seleziona tra le fonti esistenti nella cartella gtfs2 [(docu)]({docu_local_stops})"
      },
      "source": {
        "data": {
          "file": "Nome nuova fonte dati",
          "url": "URL esterno al file (zip) dei dati GTFS",
          "api_key": "Chiave API, se richiesta",
          "api_key_name": "Nome chiave API",
          "api_key_location": "posizione in cui viene applicata la chiave",
          "extract_from": "Estrai dati da:"
        },
        "description": "NOTA: con un nuovo URL/ZIP, l'operazione può richiedere parecchio tempo, \n a seconda delle dimensioni del file e delle prestazioni del sistema [(docu)]({docu_extracting})"
      },
      "agency": {
        "data": {
          "agency": "Seleziona l'azienda di trasporto (o TUTTE)"
        },
        "description": "Seleziona tra le opzioni qui sotto [(docu)]({docu_new_route})"
      },
      "route_type": {
        "data": {
          "route_type": "Tipo di trasporto"
        },
        "description": "Seleziona tra le opzioni qui sotto [(docu)]({docu_new_route})"
      },
      "route": {
        "data": {
          "route": "Nome della linea"
        },
        "description": "Seleziona tra le opzioni qui sotto [(docu)]({docu_new_route})"
      },
      "stops": {
        "data": {
          "origin": "Fermata di origine"
        },
        "description": "Seleziona la fermata di origine, elencata nell'ordine del percorso [(docu)]({docu_new_route})"
      },
      "towards": {
        "data": {
          "towards": "Direzione"
        },
        "description": "Le corse da questa fermata partono in entrambe le direzioni: in che direzione stai andando? [(docu)]({docu_new_route})"
      },
      "destination": {
        "data": {
          "destination": "Fermata di destinazione",
          "name": "Nome della linea"
        },
        "description": "Seleziona la destinazione tra le fermate effettivamente raggiunte da una corsa dall'origine scelta [(docu)]({docu_new_route})"
      },
      "stops_train": {
        "data": {
          "origin": "Inserisci la città di partenza",
          "destination": "Inserisci la città di arrivo",
          "name": "Nome della linea",
          "refresh_interval": "Intervallo di aggiornamento in minuti"
        },
        "description": "Seleziona tra le opzioni qui sotto [(docu)]({docu_setup_train})"
      },
      "remove": {
        "data": {
          "file": "Seleziona la fonte da rimuovere"
        },
        "description": "Seleziona tra le fonti esistenti nella cartella gtfs2 [(docu)]({docu_menu_options})"
      }
    },
    "error": {
      "cannot_connect": "[%key:common::config_flow::error::cannot_connect%]",
      "invalid_auth": "[%key:common::config_flow::error::invalid_auth%]",
      "unknown": "[%key:common::config_flow::error::unknown%]",
      "stop_incorrect": "Partenza e/o destinazione non corrette, forse nessun trasporto 'oggi' o non nella stessa direzione, controlla i log",
      "generic_failure": "Errore generale, controlla i log",
      "no_data_file": "Problema di raccolta dati: URL errato o nome file non presente nella cartella corretta",
      "no_zip_file": "Problema di raccolta dati: file ZIP non presente nella cartella corretta"
    },
    "abort": {
      "already_configured": "[%key:common::config_flow::abort::already_configured_device%]",
      "files_deleted": "Fonte dati eliminata, questo potrebbe influire sulle linee esistenti",
      "stop_incorrect": "Partenza e/o destinazione non corrette, \n forse nessun trasporto 'oggi' o non nella stessa direzione, \n controlla i log",
      "no_data_file": "Problema di raccolta dati: URL errato o nome file non presente nella cartella corretta",
      "no_stops": "Problema di raccolta dati: probabilmente nessuna fermata per la linea selezionata",
      "no_destination": "Nessuna fermata raggiungibile dall'origine selezionata in questa direzione",
      "generic_failure": "Errore generale, controlla i log",
      "no_zip_file": "Problema di raccolta dati: file ZIP non presente nella cartella corretta, nota che distingue tra maiuscole e minuscole",
      "stop_limit_reached": "Rilevato un numero elevato di fermate per questo raggio, \ncon possibile impatto sulle prestazioni del sistema. \n Puoi modificare il limite a tuo rischio prima di cambiare il raggio.",
      "extracting": "(Ancora) in fase di estrazione dati, richiederà del tempo [(docu)]({docu_extracting})"
    }
  },
  "options": {
    "step": {
      "init": {
        "description": "Personalizza il funzionamento dell'integrazione [(docu)]({docu_configuring_options})",
        "data": {
          "refresh_interval": "Intervallo di aggiornamento dati (in minuti)",
          "offset": "Scarto in minuti",
          "max_local_stops": "Limita il n. di fermate per evitare possibili cali di prestazioni. \nAumenta a tuo rischio",
          "source_timezone_correction": "Correzione fuso orario GTFS di origine (in ore)",
          "real_time": "Configurare l'integrazione in tempo reale? \n (richiede dati dalla stessa fonte)",
          "local_stop_refresh_interval": "Intervallo di aggiornamento dati (in minuti)",
          "timerange": "Ricerca partenze future da 'adesso' (in minuti: tra 15 e 120)",
          "check_source_dates": "sperimentale: evita di usare un nuovo zip/fonte senza informazioni aggiornate",
          "radius": "Raggio di ricerca fermate (in metri, tra 50 e 500)"
        }
      },
      "real_time": {
        "description": "Fornisci l'URL all'API in tempo reale [(docu)]({docu_configuring_options})",
        "data": {
          "trip_update_url": "URL ai dati delle corse",
          "vehicle_position_url": "URL alla posizione dei veicoli",
          "alerts_url": "URL agli avvisi",
          "api_key": "Chiave API, se richiesta",
          "api_key_name": "Nome chiave API",
          "api_key_location": "posizione in cui viene applicata la chiave",
          "accept": "Aggiungi Accept:application/x-protobuf all'intestazione"
        }
      }
    },
    "abort": {
      "stop_limit_reached": "Rilevato un numero elevato di fermate per questo raggio, \ncon possibile impatto sulle prestazioni del sistema. \n Puoi modificare il limite a tuo rischio prima di cambiare il raggio"
    }
  },
  "selector": {
    "extract_from": {
      "options": {
        "zip": "ZIP: si aspetta un file nella cartella gtfs2 con il nome qui sotto, senza estensione .zip",
        "url": "URL: usa il tuo URL qui sotto, lascia 'na' se usi uno zip"
      }
    },
    "direction": {
      "options": {
        "0": "Andata",
        "1": "Ritorno"
      }
    },
    "route_type": {
      "options": {
        "99": "Tutto tranne i treni, tra le fermate selezionate (schermata successiva)",
        "2": "Solo treni, tra città inserite manualmente (schermata successiva)"
      }
    },
    "api_key_location": {
      "options": {
        "not_applicable": "nessuna chiave utilizzata (predefinito)",
        "header": "header: costruisce la chiamata con header/chiave",
        "query_string": "query-string: costruisce la chiamata con query/chiave"
      }
    }
  },
  "services": {
    "update_gtfs": {
      "name": "Aggiorna/crea una fonte dati GTFS2",
      "description": "Tramite link o inserendo uno ZIP nella cartella gtfs2",
      "fields": {
        "extract_from": {
          "name": "Indica la fonte da usare: zip o url",
          "description": "zip (locale) o url"
        },
        "file": {
          "name": "Nome del servizio di trasporto, senza .zip",
          "description": "Se usi lo stesso nome di una fonte esistente, verrà sovrascritta"
        },
        "url": {
          "name": "URL",
          "description": "fornisci il percorso completo del file zip"
        },
        "clean_feed_info": {
          "name": "Rimuovi feed-info",
          "description": "Rimuove feed_info.txt dallo zip (usa se il contenuto del file non è corretto)"
        }
      }
    },
    "update_gtfs_rt_local": {
      "name": "Raccoglie dati GTFS in tempo reale",
      "description": "Può essere usato per corse, posizione veicoli o avvisi",
      "fields": {
        "name": {
          "name": "Nome del fornitore",
          "description": "Si consiglia vivamente di usare lo stesso dei dati statici"
        },
        "url": {
          "name": "URL",
          "description": "Fornisci il percorso completo ai dati in tempo reale"
        },
        "api_key": {
          "name": "api_key",
          "description": "fornisci la chiave API se richiesta"
        },
        "api_key_name": {
          "name": "api_key_name",
          "description": "Nome chiave API, predefinito api_key"
        },
        "api_key_location": {
          "name": "api_key_location",
          "description": "Seleziona la posizione della chiave"
        },
        "accept": {
          "name": "Accept",
          "description": "Aggiungi application/protobuf all'intestazione"
        },
        "rt_type": {
          "name": "Indica il tipo di dati in tempo reale",
          "description": "Seleziona il tipo di dati in tempo reale dalla fonte"
        },
        "entity_for_siri": {
          "name": "Linea SIRI RT",
          "description": "Sperimentale: solo tempo reale in formato SIRI (!) seleziona la tua configurazione. Vedi documentazione > service"
        },
        "debug_output": {
          "name": "debug_output",
          "description": "Salva su file locale in formato leggibile"
        }
      }
    },
    "update_gtfs_local_stops": {
      "name": "Aggiorna fermate locali GTFS",
      "description": "es. per 'persona' in movimento, da definire per ogni persona / zona",
      "fields": {
        "entity_id": {
          "name": "Entità collegata alle fermate locali",
          "description": "L'entità per cui hai configurato le fermate locali"
        }
      }
    },
    "extract_departures": {
      "name": "Estrai partenze",
      "description": "Estrae le prossime (max) 100 partenze dalla tua entità fino alla fine della giornata di domani",
      "fields": {
        "config_entry": {
          "name": "Linea da cui estrarre",
          "description": "Seleziona la configurazione partenza/fermata"
        },
        "from_time": {
          "name": "L'orario dopo il quale raccogliere le partenze",
          "description": "L'orario dopo il quale desideri ricevere gli slot. \n Se lasciato vuoto verranno estratti tutti gli slot futuri per oggi/domani. \n In yaml deve essere in formato 24 ore"
        }
      }
    },
    "extract_arrivals": {
      "name": "Estrai arrivi",
      "description": "Estrae i prossimi (max) 100 arrivi dalla tua entità fino alla fine della giornata di domani",
      "fields": {
        "config_entry": {
          "name": "Linea da cui estrarre",
          "description": "Seleziona la configurazione partenza/fermata"
        },
        "from_time": {
          "name": "L'orario dopo il quale raccogliere gli arrivi",
          "description": "L'orario dopo il quale desideri ricevere gli slot. \n Se lasciato vuoto verranno estratti tutti gli slot futuri per oggi/domani. \n In yaml deve essere in formato 24 ore"
        }
      }
    }
  }
}
