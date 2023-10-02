# Webhooks

Forbury provides webhook functionality for various events.

In order to use the webhook functionality, you must first be an existing Forbury Customer and be setup with API access.

Please see the [Quick Start Guide](https://github.com/Forbury/Integrations/wiki/Quick-Start-Guide) for more on this.

## Event types

Currently available webhook event types:

- `ModelUpload` - this is triggered when a user uploads a model to the Forbury Portal from within Excel using the Forbury Addin.
- `ModelExtractionsCompleted` - this is triggered when the models extraction process has finished generating PDFs and JPGs of your selected sheets and charts. _Please see the [Model Extractions](https://github.com/Forbury/Integrations/wiki/Model-Extractions) wiki page for more information on this process._

## Authentication options

Forbury currently provides two authentication methods.

1. **OAuth2 workflow** (*Recommended*) By providing Forbury with a `ClientId` and `ClientSecret` for authentication, you can control the permissions of your webhook endpoint with your existing authentication server.
2. **Header Secret** - Forbury will provide you with a secret, this secret can be added to your config file and ready for use with the `ForburyAuthAttribute` (see more in the [example below](#Example-usage)).

## Setup

To get started with webhooks, please first contact the Forbury development team (developers@forbury.com) with the following information, based on your desired authentication option.

_Forbury recommends using the OAuth2 workflow._

- **OAuth2**
  - `ClientId` _(required)_ - A client ID for Forbury to use to be granted an access token, with the correct permissions for the webhook endpoint.
  - `ClientSecret` _(required)_ - A client secret for Forbury to use to be granted an access token, with the correct permissions for the webhook endpoint.
  - Event type(s) _(required)_ - One or more [event type(s)](#Event-types) to be notified on.
  - Endpoint(s) _(required)_ - One or more endpoints for each event type requested (as `HttpPost`). _This can also be one single endpoint with multiple event types, this will require your own object parsing._
- **Header Secret**
  - Event type(s) _(required)_ - One or more [event type(s)](#Event-types) to be notified on.
  - Endpoint(s) _(required)_ - One or more endpoints for each event type requested (as `HttpPost`). _This can also be one single endpoint with multiple event types, this will require your own object parsing._

Please send the required information to developers@forbury.com (or directly to a member of the Forbury Development team).

## Retries

Failed webhooks will attempt to be resent up to 4 times.

## Example usage

Once you are setup, you'll now need to create an endpoint to receive webhook requests from Forbury.

Please see the examples below based on your authentication option.

### OAuth2 example _**(Recommended)**_

*ForburyController.cs*

```C#
using Forbury.Integrations.API.Models.Webhook;
using Forbury.Integrations.API.v1.Interfaces;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using System.Threading.Tasks;

namespace ForburyAPIDemo.Controllers
{
    [Authorize("forbury")]		// NOTE: Dependant on your auth provider
    [Route("forbury/webhook")]
    public class ForburyWebhookController : Controller
    {
        private readonly IForburyModelApiClient _forburyModelApiClient;

        public ForburyWebhookController(IForburyModelApiClient forburyModelApiClient)
        {
            _forburyModelApiClient = forburyModelApiClient;
        }

        [HttpPost("model")]
        public async Task ForburyModelUpload([FromBody] ModelUploadedEventDto modelUploadedEvent)
        {
            var model = await _forburyModelApiClient.GetModelById(modelUploadedEvent.ModelId);
        }
    }
}
```

### Header Secret example

Once you have your secret(s) for the endpoints requested, you are ready to get started.

*appsettings.json*

```
"Forbury": {
  ...
  "Webhooks": [{
    "Endpoint": "model",		// Should match the endpoint template your are authorizing (as seen below)
    "Secret": "YOUR_WEBHOOK_SECRET",
  }]  
}
```

*ForburyController.cs*

```C#
using Forbury.Integrations.API.Attributes;
using Forbury.Integrations.API.Models.Webhook;
using Forbury.Integrations.API.v1.Interfaces;
using Microsoft.AspNetCore.Mvc;
using System.Threading.Tasks;

namespace ForburyAPIDemo.Controllers
{
    [Route("forbury/webhook")]
    public class ForburyWebhookController : Controller
    {
        private readonly IForburyModelApiClient _forburyModelApiClient;

        public ForburyWebhookController(IForburyModelApiClient forburyModelApiClient)
        {
            _forburyModelApiClient = forburyModelApiClient;
        }

        [HttpPostForburyWebhook("model")]           // This attribute will handle the validation of the secret header for you!
        public async Task ForburyModelUpload([FromBody] ModelUploadedEventDto modelUploadedEvent)
        {
            var model = await _forburyModelApiClient.GetModelById(modelUploadedEvent.ModelId);
        }
    }
}
```
