# Casings order worker (n8n workflows)

The six live workflows behind the casings order demo, exported from revtech-agency.app.n8n.cloud on
2026-10-29. They read order emails and app orders, match each line to the casing catalogue, file the
order as a HubSpot deal and send the client a quote to approve. All are tagged `appbuilder` and
`order-worker`. For live IDs and status, see [Live in n8n](../invoice-worker/README.md#live-in-n8n).

| File | Workflow | Entry |
| --- | --- | --- |
| `1-look-up-casing-catalogue.json` | Look up casing catalogue | Tool for workflows 3 and 4 |
| `2-send-order-offer.json` | Send order offer (HubSpot quote) | Called by workflows 3 and 5 |
| `3-process-order-emails.json` | Process order emails | Gmail trigger (`to:demo+orders@appbuilder.ai is:unread`) |
| `4-order-assistant-chat.json` | Order assistant chat | `POST /webhook/order-assistant` (app) |
| `5-send-offer-for-app-order.json` | Send offer for app order | `POST /webhook/app-order-offer` (app) |
| `6-approve-order-from-offer-link.json` | Approve order from offer link | `GET` and `POST /webhook/order-approval` (link in the offer email) |

The files match the live versions node for node. Credentials are referenced by name only, every
workflow imports inactive, and the two sub-workflow IDs are placeholders.

## Import

1. Import the files in number order (n8n: Workflows, menu, Import from file). After workflows **1** and
   **2**, copy each one's workflow ID from the URL.
2. Replace the placeholders with those IDs:
   - `REPLACE_WITH_LOOK_UP_CASING_CATALOGUE_WORKFLOW_ID` in the `look_up_casing_catalogue` node of
     workflows 3 and 4.
   - `REPLACE_WITH_SEND_ORDER_OFFER_WORKFLOW_ID` in the `Send Order Offer` node of workflows 3 and 5.
3. On another n8n instance, change `https://revtech-agency.app.n8n.cloud` in the `approve_url` of the
   `Send Order Offer` node (workflows 3 and 5) so the approve link points at workflow 6.
4. In every workflow, pick the credentials on the nodes that show a warning:

   | Node type | Credential |
   | --- | --- |
   | HubSpot HTTP nodes | AppBuilder HubSpot Service Key (HubSpot app token) |
   | Anthropic Chat Model | RTA Anthropic API |
   | Gmail nodes | DaniS TMT Gmail |
   | App webhooks (4, 5) | AppBuilder app key (Header Auth, header `x-appbuilder-key`) |

   Some HubSpot nodes also list an older `HubSpot account` (OAuth) credential. It's left over from
   building and isn't used: those nodes authenticate with the app token.
5. Workflow 6's webhooks have no auth because the client opens the approve link from an email.
   Instead, `Check Approval` accepts a request only when its `deal` and `token` match that deal's
   `source_message_id` in the Orders pipeline.
6. Run a test, then publish when ready.
