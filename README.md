# toSend Go SDK

Official Go SDK for [toSend](https://tosend.com), a transactional email service for apps, websites and agencies.

[![Go Reference](https://pkg.go.dev/badge/github.com/tosend/tosend-go.svg)](https://pkg.go.dev/github.com/tosend/tosend-go)
[![Go Report Card](https://goreportcard.com/badge/github.com/tosend/tosend-go)](https://goreportcard.com/report/github.com/tosend/tosend-go)

## What is toSend?

toSend is a transactional email service, in the same category as Postmark, Mailgun, SendGrid and Resend. It delivers the email your app sends, such as password resets, receipts and notifications. It also sends marketing email, such as newsletters, to people who opted in. You can send through the REST API, an SMTP relay, or the free FluentSMTP plugin on WordPress. toSend is built by WPManageNinja, the team behind FluentSMTP, FluentCRM and Fluent Forms.

- One plan with every feature included: verified domains, 14-day searchable logs, automatic suppressions and signed webhooks
- A workspace for each project or client, with its own domains, API keys and sending reputation (the API calls a workspace a team)
- Official SDKs for [Node.js](https://github.com/tosend/tosend-node), [Python](https://github.com/tosend/tosend-python), [Go](https://github.com/tosend/tosend-go), [PHP](https://github.com/tosend/tosend-php) and [Laravel](https://github.com/tosend/tosend-laravel)
- A hosted [MCP server](https://tosend.com/docs/guide/mcp/) to manage your account from Claude, ChatGPT or any MCP client
- Data [stored in the EU](https://tosend.com/eu/)

To send email you need an API key from the [dashboard](https://dash.tosend.com) and a verified sending domain.

[Website](https://tosend.com) · [Docs](https://tosend.com/docs/) · [API reference](https://tosend.com/docs/api/introduction/) · [Pricing](https://tosend.com/pricing/)

## Features

- Send one email, or up to 100 in one batch request
- To, CC and BCC with up to 50 recipients per email, plus reply-to and custom headers
- File attachments and inline images, up to 10 MB per email
- A plain-text version is generated for you when you send only HTML
- Account info: status, credit balance, send rate and the verification status of each domain
- An Admin API client (`AdminClient`) for agencies and platforms: create a workspace for each client, add domains and read their DNS records, create sending keys, manage webhooks and suppressions, and read email logs
- `*tosend.Error` with the HTTP status code, the API's message and field errors
- Standard library only. Pass your own `http.Client` with `WithHTTPClient`
- Go 1.21 or higher

## Installation

```bash
go get github.com/tosend/tosend-go
```

## Examples

See the [examples](examples) folder for complete working examples:

- [Send Email](examples/send_email/main.go) - Send a single email
- [Batch Send](examples/batch_send/main.go) - Send multiple emails in one request
- [Account Info](examples/account_info/main.go) - Get account information and domains

```bash
export TOSEND_API_KEY=tsend_your_api_key
go run examples/send_email/main.go
```

## Quick Start

```go
package main

import (
    "fmt"
    "log"

    "github.com/tosend/tosend-go"
)

func main() {
    client := tosend.New("tsend_your_api_key")

    resp, err := client.Send(&tosend.SendEmailRequest{
        From:    tosend.Address{Email: "hello@yourdomain.com", Name: "Your App"},
        To:      []tosend.Address{{Email: "user@example.com"}},
        Subject: "Welcome!",
        HTML:    "<h1>Hello!</h1><p>Thanks for signing up.</p>",
    })
    if err != nil {
        log.Fatal(err)
    }

    fmt.Println("Message ID:", resp.MessageID)
}
```

## Usage

### Send an Email

```go
resp, err := client.Send(&tosend.SendEmailRequest{
    From: tosend.Address{
        Email: "hello@yourdomain.com",
        Name:  "Your App",
    },
    To: []tosend.Address{
        {Email: "user@example.com"},
        {Email: "another@example.com", Name: "John Doe"},
    },
    Subject: "Hello!",
    HTML:    "<h1>Welcome</h1>",
    Text:    "Welcome", // optional
})
```

### With CC, BCC, and Reply-To

```go
resp, err := client.Send(&tosend.SendEmailRequest{
    From:    tosend.Address{Email: "hello@yourdomain.com"},
    To:      []tosend.Address{{Email: "user@example.com"}},
    CC:      []tosend.Address{{Email: "cc@example.com"}},
    BCC:     []tosend.Address{{Email: "bcc@example.com"}},
    ReplyTo: &tosend.Address{Email: "support@yourdomain.com", Name: "Support"},
    Subject: "Hello",
    HTML:    "<p>Hello World</p>",
})
```

### With Attachments

```go
import (
    "encoding/base64"
    "os"
)

content, _ := os.ReadFile("invoice.pdf")
encoded := base64.StdEncoding.EncodeToString(content)

resp, err := client.Send(&tosend.SendEmailRequest{
    From:    tosend.Address{Email: "hello@yourdomain.com"},
    To:      []tosend.Address{{Email: "user@example.com"}},
    Subject: "Your Invoice",
    HTML:    "<p>Please find your invoice attached.</p>",
    Attachments: []tosend.Attachment{
        {
            Type:    "application/pdf",
            Name:    "invoice.pdf",
            Content: encoded,
        },
    },
})
```

### Inline Images

Set `ContentID` and reference it from the HTML with `cid:`:

```go
logo, _ := os.ReadFile("logo.png")

resp, err := client.Send(&tosend.SendEmailRequest{
    From:    tosend.Address{Email: "hello@yourdomain.com"},
    To:      []tosend.Address{{Email: "user@example.com"}},
    Subject: "Welcome",
    HTML:    `<img src="cid:logo@yourdomain.com" alt="Logo">`,
    Attachments: []tosend.Attachment{
        {
            Type:      "image/png",
            Name:      "logo.png",
            Content:   base64.StdEncoding.EncodeToString(logo),
            ContentID: "logo@yourdomain.com",
        },
    },
})
```

### Batch Sending

Send multiple emails in a single request:

```go
resp, err := client.Batch([]tosend.SendEmailRequest{
    {
        From:    tosend.Address{Email: "hello@yourdomain.com"},
        To:      []tosend.Address{{Email: "user1@example.com"}},
        Subject: "Hello User 1",
        HTML:    "<p>Welcome!</p>",
    },
    {
        From:    tosend.Address{Email: "hello@yourdomain.com"},
        To:      []tosend.Address{{Email: "user2@example.com"}},
        Subject: "Hello User 2",
        HTML:    "<p>Welcome!</p>",
    },
})

for _, result := range resp.Results {
    if result.Status == "success" {
        fmt.Println("Sent:", result.MessageID)
    } else {
        fmt.Println("Failed:", result.Message)
    }
}
```

### Get Account Info

```go
info, err := client.GetAccountInfo()
if err != nil {
    log.Fatal(err)
}

fmt.Println("Account:", info.Account.ID, info.Account.Status)
if info.Account.CreditBalance != nil { // nil = no credit limit
    fmt.Println("Credits:", *info.Account.CreditBalance)
}
fmt.Println("Rate limit:", info.Account.LimitPerSecond, "per second")

for _, domain := range info.Domains {
    fmt.Printf("%s: %s\n", domain.DomainName, domain.VerificationStatus)
}
```

## Admin API

`tosend.NewAdmin` returns a separate client for the [Admin API](https://tosend.com/docs/api/admin-api). It takes an admin key (`tsend_admin_...`) and returns an error for a sending key. Each call needs the matching [scope](https://tosend.com/docs/api/admin-api#scopes) on the key; a missing scope returns a `*tosend.Error` whose `Code()` is `"insufficient_scope"`.

```go
admin, err := tosend.NewAdmin(os.Getenv("TOSEND_ADMIN_KEY"))
if err != nil {
    log.Fatal(err)
}

// Act on one of your client teams (sends X-Account-Id)
client := admin.ForAccount(4203)

domain, err := client.CreateDomain("client.example.com")
detail, err := client.GetDomain(domain.ID)
fmt.Println(detail.DNSRecords.DKIM.Content) // show these records to your client

// Needs api_keys:write and emails:send
key, err := client.CreateSendingKey("Client: Acme Corp", "")
fmt.Println(key.APIKey) // returned once, store it now

// Needs emails:send
_, err = client.Send(&tosend.SendEmailRequest{
    From:    tosend.Address{Email: "hello@client.example.com"},
    To:      []tosend.Address{{Email: "user@example.com"}},
    Subject: "Hi",
    HTML:    "<p>Hello</p>",
})
```

Also available: `GetInfo`, `ListDomains`, `DeleteDomain`, `ListEmails`, `GetEmail`, `ListSuppressions`, `DeleteSuppression`, `ListWebhooks`, `CreateWebhook`, `UpdateWebhook`, `DeleteWebhook`, `ListSendingKeys`, `DeleteSendingKey`, `ListTeams`, `CreateTeam`, `CreateTeamInRegion` (`CreateTeamInRegion("Acme", tosend.RegionEU)`; the region can't be changed later), `UpdateTeam` and `Batch`. List methods take paging parameters and return a `*tosend.Page[T]` with `Data`, `Total`, `Page` and `PerPage`.

## Configuration

### With Options

```go
import "time"

client := tosend.New("tsend_your_api_key",
    tosend.WithBaseURL("https://api.tosend.com"),
    tosend.WithTimeout(60 * time.Second),
)
```

### Custom HTTP Client

```go
httpClient := &http.Client{
    Timeout: 60 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns: 10,
    },
}

client := tosend.New("tsend_your_api_key",
    tosend.WithHTTPClient(httpClient),
)
```

## Error Handling

```go
resp, err := client.Send(&tosend.SendEmailRequest{
    From:    tosend.Address{Email: "hello@yourdomain.com"},
    To:      []tosend.Address{{Email: "user@example.com"}},
    Subject: "Hello",
    HTML:    "<p>Hello</p>",
})

if err != nil {
    if apiErr, ok := err.(*tosend.Error); ok {
        fmt.Println("Error:", apiErr.Message)
        fmt.Println("Status:", apiErr.StatusCode)
        fmt.Println("Type:", apiErr.ErrorType)   // empty for Admin API errors
        fmt.Println("Details:", apiErr.Errors)    // map[string]any
        fmt.Println("Code:", apiErr.Code())       // e.g. "insufficient_scope"
    } else {
        fmt.Println("Error:", err)
    }
    return
}

fmt.Println("Sent:", resp.MessageID)
```

## MCP server

toSend has a hosted [MCP](https://modelcontextprotocol.io) server, so an AI assistant or coding agent can work with a toSend account directly. It can add a domain and list the DNS records that are missing, create a sending key, look up whether an email was delivered, and list bounces and suppressions. There is nothing to install.

| Setting | Value |
|---|---|
| Server URL | `https://mcp.tosend.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth. You approve the connection in the toSend dashboard and choose the workspace and permissions |

Claude Code:

```bash
claude mcp add --transport http tosend https://mcp.tosend.com/mcp
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "tosend": { "url": "https://mcp.tosend.com/mcp" }
  }
}
```

Claude, ChatGPT and VS Code are covered in the [MCP guide](https://tosend.com/docs/guide/mcp/). The server is listed in the official [MCP Registry](https://registry.modelcontextprotocol.io) as `com.tosend/tosend`, and the [tosend-mcp repository](https://github.com/tosend/tosend-mcp) has the full tool list.

## API limits and behaviour

| | |
|---|---|
| Base URL | `https://api.tosend.com` |
| Sending key | Starts with `tsend_`. Create it in the [dashboard](https://dash.tosend.com/app/api-keys). It can be restricted to one sending domain |
| Admin key | Starts with `tsend_admin_`. Used only by the Admin API client |
| From address | Must use a domain you have verified in toSend |
| Recipients | Up to 50 per email across `to`, `cc` and `bcc` |
| Attachments | Up to 10 MB per email in total |
| Batch | Up to 100 emails per request |
| Rate limit | The API returns `429` with a `Retry-After` header. Wait that long, then send the same request again |
| SMTP | `smtp.tosend.com` on port 465 (SSL/TLS) or 587 (STARTTLS), if you prefer SMTP to the API |

Full details are in the [API reference](https://tosend.com/docs/api/introduction/).

## Requirements

- Go 1.21 or higher

## License

MIT
