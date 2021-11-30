The supplier service uses edo, mapper and other services to get an up-to-date list of suppliers. Edo uses this list to get materialized settings for available suppliers for counterparties, agencies and agents. The mapper updater uses this service to get a list of suppliers whose statics need to be loaded on daily launch.

The basic functionality included in the draft can be extended by adding vendor-specific settings to the service.

The enable-disable and get suppliers for a specific counterparty, agency, agent in edo will use this service to get information about which suppliers are globally disabled.

Supplier management endpoints will be used in the administrative panel.

Endpoints:
1) GET /suppliers Lists all suppliers in the format:
GET /suppliers Lists all suppliers in the format: [ { "id": 6, "name": "Columbus", "isEnabled": true, "connectorUrl": "https://wq-dev.happytravel.com" }, { "id": 1, "name": "Etg", "isEnabled": true, "connectorUrl": "https://etg-dev.happytravel.com" } ]

2) POST /suppliers Adds a new supplier.

3) PUT /suppliers/{supplierName} Changes the name and / or Url of the supplier

4) DELETE /suppliers/{supplierName} Deletes the given supplier

5) PUT /suppliers/{supplierName}/enable Enables the specified supplier

6) PUT /suppliers/{supplierName}/disable Disables the specified supplier

7) GET /suppliers/{supplierName} Returns supplier details (contact details of the supplier's technical support, a link to the site with the supplier's API documentation). Available from the admin panel for supplier information
