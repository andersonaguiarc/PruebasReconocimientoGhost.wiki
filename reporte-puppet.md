# Reporte Puppet
A continuación, se presenta el reporte de puppet

## Ambiente de ejecución
| Key | Value |
| -- | -- |
| Cypress:      |  12.11.0                                      |
| Browser:      |  Electron 106 (headless)                      |
| Node Version: |  v18.16.0 (/usr/local/bin/node)               |
| Specs:        |  2 found (monkey.cy.js, smart-monkey.cy.js)   |
| Searched:     |  cypress/e2e/**/*.cy.{js,jsx,ts,tsx}          |

## Resultado ejecución

El siguiente json representa el proceso de pruebas ejecutado por el ripper, donde se evidencia el paso por los diferentes nodos y los errores identificados para la interacción dada

```json
{
	"nodes": [{
		"state": 0,
		"url": "http://localhost:2368/ghost/",
		"errors": ["{\n  \"_type\": \"error\",\n  \"_text\": \"Failed to load resource: the server responded with a status of 403 (Forbidden)\",\n  \"_args\": [],\n  \"_location\": {\n    \"url\": \"http://localhost:2368/ghost/api/v3/admin/users/me/?include=roles\"\n  }\n}"]
	}, {
		"state": 1,
		"url": "http://localhost:2368/ghost/",
		"errors": ["{\n  \"_type\": \"error\",\n  \"_text\": \"Failed to load resource: the server responded with a status of 403 (Forbidden)\",\n  \"_args\": [],\n  \"_location\": {\n    \"url\": \"http://localhost:2368/ghost/api/v3/admin/users/me/?include=roles\"\n  }\n}"]
	}, {
		"state": 2,
		"url": "http://localhost:2368/ghost/#/editor/post/",
		"errors": []
	}, {
		"state": 3,
		"url": "http://localhost:2368/ghost/#/editor/post/",
		"errors": []
	}, ...],
	"links": [{
		"source": 0,
		"target": 1,
		"interaction": "button-click"
	}, {
		"source": 0,
		"target": 2,
		"interaction": "link-click"
	}, {
		"source": 2,
		"target": 3,
		"interaction": "button-click"
	},...]
}
```

## Análisis

Mediante la herramienta se puede identificar los diferentes nodos por los cuales realizó las pruebas, donde se recorrio un total de 110 para interacciones tales como (btn-click y link-click)

### Links

- http://localhost:2368/
- http://localhost:2368/ghost/
- http://localhost:2368/ghost/#/editor/post/
- http://localhost:2368/ghost/#/pages/
- http://localhost:2368/ghost/#/posts/
- http://localhost:2368/ghost/#/posts/?type=draft
- http://localhost:2368/ghost/#/posts/?type=published
- http://localhost:2368/ghost/#/posts/?type=scheduled
- http://localhost:2368/ghost/#/posts_loading/
- http://localhost:2368/ghost/#/settings/code-injection/
- http://localhost:2368/ghost/#/settings/design/
- http://localhost:2368/ghost/#/settings/general/
- http://localhost:2368/ghost/#/settings/integrations/
- http://localhost:2368/ghost/#/settings/labs/
- http://localhost:2368/ghost/#/site/
- http://localhost:2368/ghost/#/staff/
- http://localhost:2368/ghost/#/staff/jefferson/
- http://localhost:2368/ghost/#/tags/
- https://ghost.org/help/using-the-editor/



































