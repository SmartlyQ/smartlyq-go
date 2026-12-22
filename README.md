# SmartlyQ Go SDK

The official Go SDK for the [SmartlyQ API](https://docs.smartlyq.com) - social posting and scheduling, AI content generation (articles, images, video, audio, presentations), SEO research, CRM, chatbots, and more, from one API key.

- **Zero dependencies** - built on `net/http` and `encoding/json` only.
- **Batteries included** - automatic retries with backoff, idempotency keys, request timeouts, typed errors.
- **Context aware** - every method takes a `context.Context` for cancellation and deadlines.

## Installation

```bash
go get github.com/SmartlyQ/smartlyq-go
```

Requires Go 1.22+.

## Quickstart

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	smartlyq "github.com/SmartlyQ/smartlyq-go"
)

func main() {
	client := smartlyq.NewClient(os.Getenv("SMARTLYQ_API_KEY"))
	ctx := context.Background()

	// Who am I?
	me, err := client.Account.GetMe(ctx, nil)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(string(me.Data))

	// Generate an image with AI
	image, err := client.Images.Generate(ctx, map[string]any{
		"prompt": "A minimalist product shot of a smart speaker",
	}, nil)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(string(image.Data))

	// Publish a social post
	post, err := client.Social.CreatePost(ctx, map[string]any{
		"text":        "Hello from the SmartlyQ SDK!",
		"account_ids": []string{"acc_123"},
	}, nil)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(string(post.Data))
}
```

Get an API key from your [Developer Dashboard](https://app.smartlyq.com). Keys look like `sqk_live_...` (production) or `sqk_test_...` (sandbox - free simulated responses, no charges).

## Configuration

```go
client := smartlyq.NewClient(
	"sqk_live_xxxxxxxxxxxx", // or leave empty to use SMARTLYQ_API_KEY
	smartlyq.WithTimeout(60*time.Second),   // per-request timeout
	smartlyq.WithMaxRetries(2),             // automatic retries on 429/5xx
	smartlyq.WithBaseURL("https://api.smartlyq.com/v1"),
	smartlyq.WithHTTPClient(&http.Client{}),
)
```

Per-request options are accepted as the last argument of every method (pass `nil` for defaults):

```go
post, err := client.Social.CreatePost(ctx, body, &smartlyq.RequestOptions{
	IdempotencyKey: "my-unique-key", // safe retries for writes
	ProfileID:      "prof_123",      // act on behalf of a managed Profile
})
```

## Responses

Every method returns a `*smartlyq.Envelope`. The `Data` field is raw JSON so you can unmarshal it into your own types:

```go
resp, err := client.Jobs.Get(ctx, "job_123", nil)
if err != nil {
	log.Fatal(err)
}

var job struct {
	Status string          `json:"status"`
	Result json.RawMessage `json:"result"`
}
if err := resp.UnmarshalData(&job); err != nil {
	log.Fatal(err)
}
```

## Async jobs

Generation endpoints (articles, images, videos, audio) are asynchronous: they return a job. Poll it until it completes:

```go
resp, _ := client.Videos.Generate(ctx, map[string]any{
	"prompt": "A 5s product teaser",
	"model":  "standard",
}, nil)

var gen struct {
	JobID string `json:"job_id"`
}
_ = resp.UnmarshalData(&gen)

for {
	jobResp, err := client.Jobs.Get(ctx, gen.JobID, nil)
	if err != nil {
		log.Fatal(err)
	}
	var job struct {
		Status string `json:"status"`
	}
	_ = jobResp.UnmarshalData(&job)
	if job.Status != "processing" && job.Status != "queued" {
		break
	}
	time.Sleep(3 * time.Second)
}
```

## Error handling

Every non-2xx response returns a typed `*smartlyq.APIError`:

```go
_, err := client.Articles.Generate(ctx, map[string]any{"topic": "AI trends"}, nil)
if err != nil {
	var apiErr *smartlyq.APIError
	if errors.As(err, &apiErr) {
		fmt.Println(apiErr.StatusCode, apiErr.Code, apiErr.Message, apiErr.RequestID)
	}
}
```

## API Reference

All methods below are available on the client. Every method also accepts a trailing `opts *smartlyq.RequestOptions` argument (shown here as omitted - pass `nil` for defaults). Full request/response documentation lives at [docs.smartlyq.com](https://docs.smartlyq.com).

<!-- BEGIN GENERATED REFERENCE -->

### Account

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Account.GetMe(ctx)` | `GET /me` | Get current user profile |
| `client.Account.GetMeUsage(ctx, query)` | `GET /me/usage` | Get usage summary |
| `client.Account.GetMeBalance(ctx)` | `GET /me/balance` | Get wallet balance |
| `client.Account.GetBilling(ctx)` | `GET /me/billing` | Billing overview |

### Ads

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Ads.ListCampaigns(ctx, query)` | `GET /ads/campaigns` | List campaigns |
| `client.Ads.CreateCampaign(ctx, body)` | `POST /ads/campaigns` | Create a campaign |
| `client.Ads.GetCampaign(ctx, id)` | `GET /ads/campaigns/{id}` | Get a campaign |
| `client.Ads.UpdateCampaign(ctx, id, body)` | `PATCH /ads/campaigns/{id}` | Update a campaign |
| `client.Ads.DeleteCampaign(ctx, id)` | `DELETE /ads/campaigns/{id}` | Delete a campaign |
| `client.Ads.PauseCampaign(ctx, id, body)` | `POST /ads/campaigns/{id}/pause` | Pause a campaign |
| `client.Ads.ResumeCampaign(ctx, id, body)` | `POST /ads/campaigns/{id}/resume` | Resume a campaign |
| `client.Ads.DuplicateCampaign(ctx, id)` | `POST /ads/campaigns/{id}/duplicate` | Duplicate a campaign |
| `client.Ads.CreateAdSet(ctx, id, body)` | `POST /ads/campaigns/{id}/ad-sets` | Add an ad set to a campaign |
| `client.Ads.ArchiveCampaign(ctx, id)` | `POST /ads/campaigns/{id}/archive` | Archive a campaign |
| `client.Ads.BulkCampaignStatus(ctx, body)` | `POST /ads/campaigns/bulk-status` | Bulk pause/resume campaigns |
| `client.Ads.ListSets(ctx, query)` | `GET /ads/ad-sets` | List ad sets |
| `client.Ads.GetSet(ctx, id)` | `GET /ads/ad-sets/{id}` | Get an ad set |
| `client.Ads.UpdateSet(ctx, id, body)` | `PATCH /ads/ad-sets/{id}` | Update an ad set |
| `client.Ads.DeleteSet(ctx, id)` | `DELETE /ads/ad-sets/{id}` | Delete an ad set |
| `client.Ads.PauseSet(ctx, id, body)` | `POST /ads/ad-sets/{id}/pause` | Pause an ad set |
| `client.Ads.ResumeSet(ctx, id, body)` | `POST /ads/ad-sets/{id}/resume` | Resume an ad set |
| `client.Ads.DuplicateSet(ctx, id)` | `POST /ads/ad-sets/{id}/duplicate` | Duplicate an ad set |
| `client.Ads.CreateAdSetAds(ctx, id, body)` | `POST /ads/ad-sets/{id}/ads` | Add ads to an ad set |
| `client.Ads.GetLaunch(ctx, id)` | `GET /ads/launches/{id}` | Get an ad launch |
| `client.Ads.ArchiveSet(ctx, id)` | `POST /ads/ad-sets/{id}/archive` | Archive an ad set |
| `client.Ads.List(ctx, query)` | `GET /ads/ads` | List ads |
| `client.Ads.ListMedia(ctx, query)` | `GET /ads/media` | List the Meta media library |
| `client.Ads.UploadMedia(ctx, body)` | `POST /ads/media` | Save to the Meta media library |
| `client.Ads.Get(ctx, id)` | `GET /ads/ads/{id}` | Get an ad |
| `client.Ads.Update(ctx, id, body)` | `PATCH /ads/ads/{id}` | Change an ad |
| `client.Ads.Delete(ctx, id)` | `DELETE /ads/ads/{id}` | Delete an ad |
| `client.Ads.Pause(ctx, id, body)` | `POST /ads/ads/{id}/pause` | Pause an ad |
| `client.Ads.Resume(ctx, id, body)` | `POST /ads/ads/{id}/resume` | Resume an ad |
| `client.Ads.Duplicate(ctx, id)` | `POST /ads/ads/{id}/duplicate` | Duplicate an ad |
| `client.Ads.Archive(ctx, id)` | `POST /ads/ads/{id}/archive` | Archive an ad |
| `client.Ads.ListAudiences(ctx, query)` | `GET /ads/audiences` | List audiences |
| `client.Ads.CreateAudience(ctx, body)` | `POST /ads/audiences` | Create an audience |
| `client.Ads.ListPixels(ctx, query)` | `GET /ads/pixels` | List pixels / conversion destinations |
| `client.Ads.CreatePixel(ctx, body)` | `POST /ads/pixels` | Create a Meta pixel |
| `client.Ads.GetPixel(ctx, id, query)` | `GET /ads/pixels/{id}` | Get one pixel with its events |
| `client.Ads.ListLeadForms(ctx, query)` | `GET /ads/lead-forms` | List lead forms |
| `client.Ads.CreateLeadForm(ctx, body)` | `POST /ads/lead-forms` | Create a lead form |
| `client.Ads.ListCreatives(ctx, query)` | `GET /ads/creatives` | List creatives |
| `client.Ads.CreateCreative(ctx, body)` | `POST /ads/creatives` | Create a creative |
| `client.Ads.UpdateCreative(ctx, id, body)` | `PATCH /ads/creatives/{id}` | Update a creative |
| `client.Ads.DeleteCreative(ctx, id)` | `DELETE /ads/creatives/{id}` | Delete a creative |
| `client.Ads.ListAccounts(ctx)` | `GET /ads/accounts` | List connected ad accounts |
| `client.Ads.AccountsDiagnostics(ctx)` | `GET /ads/accounts/diagnostics` | Account health and rate-limit diagnostics |
| `client.Ads.ListAuditLog(ctx, query)` | `GET /ads/audit-log` | List audit log entries |
| `client.Ads.AudienceEstimate(ctx, body)` | `POST /ads/estimate` | Audience-size estimate |
| `client.Ads.SyncAccounts(ctx)` | `POST /ads/sync` | Trigger an account sync |
| `client.Ads.GetResults(ctx, query)` | `GET /ads/results` | Rank results over any dates or all time |
| `client.Ads.Analytics(ctx, query)` | `GET /ads/analytics` | Ads performance analytics |
| `client.Ads.TargetingSearch(ctx, query)` | `GET /ads/targeting-search` | Search Meta interest targeting |
| `client.Ads.ListPages(ctx, query)` | `GET /ads/pages` | List the Facebook Pages of an ad account |
| `client.Ads.ListPagePosts(ctx, pageId, query)` | `GET /ads/pages/{page_id}/posts` | List a Page's organic posts |

### AI Captain

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Captain.SendMessage(ctx, body)` | `POST /captain/messages` | Send AI Captain message |
| `client.Captain.ListConversations(ctx, query)` | `GET /captain/conversations` | List AI Captain conversations |
| `client.Captain.GetConversation(ctx, conversationId)` | `GET /captain/conversations/{conversation_id}` | Get AI Captain conversation |

### Analytics

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Analytics.GetOverview(ctx, query)` | `GET /analytics/overview` | Get analytics overview |
| `client.Analytics.GetPosts(ctx, query)` | `GET /analytics/posts` | Get post analytics |
| `client.Analytics.GetAccount(ctx, accountId)` | `GET /analytics/accounts/{account_id}` | Get account analytics |
| `client.Analytics.DailyMetrics(ctx, query)` | `GET /analytics/daily-metrics` | Daily metrics |
| `client.Analytics.BestTime(ctx, query)` | `GET /analytics/best-time` | Best time to post |
| `client.Analytics.ContentDecay(ctx, query)` | `GET /analytics/content-decay` | Content decay |
| `client.Analytics.PostingFrequency(ctx, query)` | `GET /analytics/posting-frequency` | Posting frequency vs engagement |
| `client.Analytics.PostTimeline(ctx, postId)` | `GET /analytics/posts/{post_id}/timeline` | Post metric timeline |
| `client.Analytics.InboxVolume(ctx, query)` | `GET /analytics/inbox/volume` | Inbox volume |
| `client.Analytics.InboxHeatmap(ctx, query)` | `GET /analytics/inbox/heatmap` | Inbox heatmap |
| `client.Analytics.InboxSourceBreakdown(ctx, query)` | `GET /analytics/inbox/source-breakdown` | Inbox source breakdown |
| `client.Analytics.InboxResponseTime(ctx, query)` | `GET /analytics/inbox/response-time` | Inbox response time |
| `client.Analytics.InboxTopAccounts(ctx, query)` | `GET /analytics/inbox/top-accounts` | Inbox top accounts |
| `client.Analytics.InboxConversations(ctx, query)` | `GET /analytics/inbox/conversations` | Inbox conversation stats |
| `client.Analytics.InboxConversationDetail(ctx, conversationId)` | `GET /analytics/inbox/conversations/{conversation_id}` | Conversation analytics |
| `client.Analytics.GetYoutubeChannelInsights(ctx, query)` | `GET /analytics/youtube/channel-insights` | YouTube channel insights |
| `client.Analytics.GetYoutubeDailyViews(ctx, query)` | `GET /analytics/youtube/daily-views` | YouTube daily views |
| `client.Analytics.GetYoutubeVideoRetention(ctx, query)` | `GET /analytics/youtube/video-retention` | YouTube audience retention |
| `client.Analytics.GetYoutubeDemographics(ctx, query)` | `GET /analytics/youtube/demographics` | YouTube viewer demographics |

### Articles

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Articles.Generate(ctx, body)` | `POST /articles/generate` | Generate article |
| `client.Articles.List(ctx, query)` | `GET /articles` | List articles |
| `client.Articles.Get(ctx, articleId)` | `GET /articles/{article_id}` | Get article |
| `client.Articles.Delete(ctx, articleId)` | `DELETE /articles/{article_id}` | Delete article |

### Audio

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Audio.TextToSpeech(ctx, body)` | `POST /audio/text-to-speech` | Text to speech |
| `client.Audio.SpeechToText(ctx, body)` | `POST /audio/speech-to-text` | Speech to text |
| `client.Audio.Get(ctx, audioId)` | `GET /audio/{audio_id}` | Get audio |

### Automations

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Automations.List(ctx, query)` | `GET /automations` | List automations |
| `client.Automations.Get(ctx, automationId)` | `GET /automations/{automation_id}` | Get automation |
| `client.Automations.Activate(ctx, automationId)` | `POST /automations/{automation_id}/activate` | Activate automation |
| `client.Automations.Deactivate(ctx, automationId)` | `POST /automations/{automation_id}/deactivate` | Pause automation |
| `client.Automations.Trigger(ctx, automationId, body)` | `POST /automations/{automation_id}/trigger` | Trigger automation |
| `client.Automations.Duplicate(ctx, automationId)` | `POST /automations/{automation_id}/duplicate` | Duplicate an automation |
| `client.Automations.ListVersions(ctx, automationId)` | `GET /automations/{automation_id}/versions` | List automation versions |
| `client.Automations.GetVersion(ctx, automationId, version)` | `GET /automations/{automation_id}/versions/{version}` | Get one automation version |
| `client.Automations.RestoreVersion(ctx, automationId, version)` | `POST /automations/{automation_id}/versions/{version}/restore` | Restore an automation version |
| `client.Automations.ListRuns(ctx, automationId, query)` | `GET /automations/{automation_id}/runs` | List runs |
| `client.Automations.GetRun(ctx, automationId, runId)` | `GET /automations/{automation_id}/runs/{run_id}` | Get run |

### Calendar

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Calendar.ListEventTypes(ctx)` | `GET /calendar/event-types` | List booking pages |
| `client.Calendar.ListSlots(ctx, query)` | `GET /calendar/slots` | List open slots |
| `client.Calendar.ListBookings(ctx, query)` | `GET /calendar/bookings` | List bookings |
| `client.Calendar.CreateBooking(ctx, body)` | `POST /calendar/bookings` | Take a booking |
| `client.Calendar.CancelBooking(ctx, id, body)` | `POST /calendar/bookings/{id}/cancel` | Cancel a booking |
| `client.Calendar.GetBooking(ctx, id)` | `GET /calendar/bookings/{id}` | Get a booking |
| `client.Calendar.SetBookingStatus(ctx, id, body)` | `POST /calendar/bookings/{id}/status` | Set a booking's status |
| `client.Calendar.RescheduleBooking(ctx, id, body)` | `POST /calendar/bookings/{id}/reschedule` | Reschedule a booking |
| `client.Calendar.DeclineBooking(ctx, id, body)` | `POST /calendar/bookings/{id}/decline` | Decline a booking |
| `client.Calendar.MarkBookingNoShow(ctx, id, body)` | `POST /calendar/bookings/{id}/no-show` | Mark who did not come |
| `client.Calendar.AddBookingGuests(ctx, id, body)` | `POST /calendar/bookings/{id}/guests` | Add guests to a booking |
| `client.Calendar.ListBookingNotes(ctx, id)` | `GET /calendar/bookings/{id}/notes` | List booking notes |
| `client.Calendar.AddBookingNote(ctx, id, body)` | `POST /calendar/bookings/{id}/notes` | Add a booking note |
| `client.Calendar.DeleteBookingNote(ctx, id, noteId)` | `DELETE /calendar/bookings/{id}/notes/{note_id}` | Delete a booking note |
| `client.Calendar.ListBlockedTimes(ctx, query)` | `GET /calendar/blocked-times` | List blocked time |
| `client.Calendar.CreateBlockedTime(ctx, body)` | `POST /calendar/blocked-times` | Block off time |
| `client.Calendar.DeleteBlockedTime(ctx, id)` | `DELETE /calendar/blocked-times/{id}` | Free blocked time |
| `client.Calendar.ListAvailabilitySchedules(ctx)` | `GET /calendar/availability` | List availability schedules |
| `client.Calendar.CreateAvailabilitySchedule(ctx, body)` | `POST /calendar/availability` | Create an availability schedule |
| `client.Calendar.UpdateAvailabilitySchedule(ctx, id, body)` | `PATCH /calendar/availability/{id}` | Update an availability schedule |
| `client.Calendar.DeleteAvailabilitySchedule(ctx, id)` | `DELETE /calendar/availability/{id}` | Delete an availability schedule |
| `client.Calendar.ListBusyTimes(ctx, query)` | `GET /calendar/busy-times` | List busy times |

### Chatbot

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Chatbots.List(ctx, query)` | `GET /chatbots` | List chatbots |
| `client.Chatbots.Create(ctx, body)` | `POST /chatbots` | Create chatbot |
| `client.Chatbots.Get(ctx, id)` | `GET /chatbots/{id}` | Get chatbot |
| `client.Chatbots.Update(ctx, id, body)` | `PATCH /chatbots/{id}` | Update chatbot |
| `client.Chatbots.Delete(ctx, id)` | `DELETE /chatbots/{id}` | Delete chatbot |
| `client.Chatbots.Train(ctx, id)` | `POST /chatbots/{id}/train` | Start chatbot training |
| `client.Chatbots.GetTrainStatus(ctx, id)` | `GET /chatbots/{id}/train-status` | Get chatbot training status |
| `client.Chatbots.SendMessage(ctx, id, body)` | `POST /chatbots/{id}/messages` | Send chatbot message |
| `client.Chatbots.ListConversations(ctx, id, query)` | `GET /chatbots/{id}/conversations` | List chatbot conversations |
| `client.Chatbots.GetConversationMessages(ctx, id, convId)` | `GET /chatbots/{id}/conversations/{conv_id}/messages` | Get conversation messages |

### Comments

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Comments.List(ctx, query)` | `GET /social/comments` | List comments |
| `client.Comments.ReplyTo(ctx, commentId, body)` | `POST /social/comments/{comment_id}/reply` | Reply to a comment |
| `client.Comments.Hide(ctx, commentId)` | `POST /social/comments/{comment_id}/hide` | Hide or unhide a comment |
| `client.Comments.Moderate(ctx, commentId, body)` | `POST /social/comments/{comment_id}/moderate` | Approve or reject a comment |
| `client.Comments.Like(ctx, commentId)` | `POST /social/comments/{comment_id}/like` | Like a comment |
| `client.Comments.Unlike(ctx, commentId)` | `DELETE /social/comments/{comment_id}/like` | Unlike a comment |
| `client.Comments.Delete(ctx, commentId)` | `DELETE /social/comments/{comment_id}` | Delete a comment |
| `client.Comments.GetPost(ctx, postId)` | `GET /social/comments/{post_id}` | Get one post's comments (threaded) |

### Content

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Content.Rewrite(ctx, body)` | `POST /content/rewrite` | Rewrite content |
| `client.Content.GenerateCaption(ctx, body)` | `POST /content/caption` | Generate a social caption |

### CRM

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.CRM.DeleteContact(ctx, id)` | `DELETE /contacts/{id}` | Delete contact |
| `client.CRM.UpdateCustomField(ctx, id, body)` | `PATCH /custom-fields/{id}` | Update custom field |
| `client.CRM.BulkImportContacts(ctx, body)` | `POST /contacts/bulk` | Bulk import contacts |
| `client.CRM.ContactChannels(ctx, id)` | `GET /contacts/{id}/channels` | Contact channels |

### CRM Companies

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.CRMCompanies.List(ctx, query)` | `GET /companies` | List companies |
| `client.CRMCompanies.Create(ctx, body)` | `POST /companies` | Create a company |
| `client.CRMCompanies.Get(ctx, id)` | `GET /companies/{id}` | Get a company |
| `client.CRMCompanies.Update(ctx, id, body)` | `PATCH /companies/{id}` | Update a company |
| `client.CRMCompanies.Delete(ctx, id)` | `DELETE /companies/{id}` | Delete a company |
| `client.CRMCompanies.LinkContact(ctx, id, body)` | `POST /companies/{id}/contacts` | Link a contact to a company |
| `client.CRMCompanies.UnlinkContact(ctx, id, body)` | `DELETE /companies/{id}/contacts` | Unlink a contact from a company |

### CRM Contacts

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Contacts.List(ctx, query)` | `GET /contacts` | List contacts |
| `client.Contacts.Create(ctx, body)` | `POST /contacts` | Create or upsert a contact |
| `client.Contacts.Get(ctx, id)` | `GET /contacts/{id}` | Get a contact |
| `client.Contacts.Update(ctx, id, body)` | `PATCH /contacts/{id}` | Update a contact |
| `client.Contacts.AddTags(ctx, id, body)` | `POST /contacts/{id}/tags` | Add tags to a contact |
| `client.Contacts.RemoveTags(ctx, id, body)` | `DELETE /contacts/{id}/tags` | Remove tags from a contact |
| `client.Contacts.ListNotes(ctx, id)` | `GET /contacts/{id}/notes` | List contact notes |
| `client.Contacts.AddNote(ctx, id, body)` | `POST /contacts/{id}/notes` | Add a note to a contact |
| `client.Contacts.UpdateNote(ctx, id, noteId, body)` | `PATCH /contacts/{id}/notes/{note_id}` | Edit a contact note |
| `client.Contacts.DeleteNote(ctx, id, noteId)` | `DELETE /contacts/{id}/notes/{note_id}` | Delete a contact note |
| `client.Contacts.Enroll(ctx, id, body)` | `POST /contacts/{id}/enroll` | Enroll a contact in an automation |
| `client.Contacts.AddMessage(ctx, id, body)` | `POST /contacts/{id}/messages` | Log a message on a contact's timeline |
| `client.Contacts.SetField(ctx, id, slug, body)` | `PUT /contacts/{id}/fields/{slug}` | Set one custom field |
| `client.Contacts.ClearField(ctx, id, slug)` | `DELETE /contacts/{id}/fields/{slug}` | Clear one custom field |

### CRM Custom Fields

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.CustomFields.List(ctx)` | `GET /custom-fields` | List custom fields |
| `client.CustomFields.Create(ctx, body)` | `POST /custom-fields` | Create a custom field |
| `client.CustomFields.Delete(ctx, id)` | `DELETE /custom-fields/{id}` | Delete a custom field |

### CRM Opportunities

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Opportunities.ListPipelines(ctx)` | `GET /pipelines` | List pipelines |
| `client.Opportunities.CreatePipeline(ctx, body)` | `POST /pipelines` | Create a pipeline |
| `client.Opportunities.ListPipelineStages(ctx, id)` | `GET /pipelines/{id}/stages` | List a pipeline's stages |
| `client.Opportunities.List(ctx, query)` | `GET /opportunities` | List opportunities |
| `client.Opportunities.Create(ctx, body)` | `POST /opportunities` | Create an opportunity |
| `client.Opportunities.Get(ctx, id)` | `GET /opportunities/{id}` | Get an opportunity |
| `client.Opportunities.Update(ctx, id, body)` | `PATCH /opportunities/{id}` | Update an opportunity |
| `client.Opportunities.Delete(ctx, id)` | `DELETE /opportunities/{id}` | Delete an opportunity |
| `client.Opportunities.UpdateStatus(ctx, id, body)` | `POST /opportunities/{id}/status` | Update opportunity status |

### CRM Tags

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.CRMTags.List(ctx)` | `GET /tags` | List tags |
| `client.CRMTags.Create(ctx, body)` | `POST /tags` | Create a tag |
| `client.CRMTags.Rename(ctx, body)` | `POST /tags/rename` | Rename a tag |
| `client.CRMTags.Merge(ctx, body)` | `POST /tags/merge` | Merge tags |
| `client.CRMTags.Delete(ctx, body)` | `POST /tags/delete` | Delete a tag |

### CRM Tasks

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.CRMTasks.List(ctx, query)` | `GET /tasks` | List tasks |
| `client.CRMTasks.Create(ctx, body)` | `POST /tasks` | Create a task |
| `client.CRMTasks.Get(ctx, id)` | `GET /tasks/{id}` | Get a task |
| `client.CRMTasks.Update(ctx, id, body)` | `PATCH /tasks/{id}` | Update a task |
| `client.CRMTasks.Delete(ctx, id)` | `DELETE /tasks/{id}` | Delete a task |
| `client.CRMTasks.LogTime(ctx, id, body)` | `POST /tasks/{id}/time` | Log time on a task |

### Direct Messages

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Messages.ListConversations(ctx, query)` | `GET /social/conversations` | List DM conversations |
| `client.Messages.List(ctx, conversationId, query)` | `GET /social/conversations/{conversation_id}/messages` | List messages in a conversation |
| `client.Messages.Send(ctx, conversationId, body)` | `POST /social/conversations/{conversation_id}/messages` | Send a direct message |
| `client.Messages.MarkConversationRead(ctx, conversationId)` | `POST /social/conversations/{conversation_id}/read` | Mark a conversation read |
| `client.Messages.Delete(ctx, conversationId, messageId)` | `DELETE /social/conversations/{conversation_id}/messages/{message_id}` | Delete a sent message |
| `client.Messages.ReactTo(ctx, conversationId, messageId, body)` | `POST /social/conversations/{conversation_id}/messages/{message_id}/reactions` | React to a message |
| `client.Messages.RemoveReaction(ctx, conversationId, messageId)` | `DELETE /social/conversations/{conversation_id}/messages/{message_id}/reactions` | Remove a message reaction |

### Edits

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Edits.List(ctx, query)` | `GET /edits` | List video edits |
| `client.Edits.Create(ctx, body)` | `POST /edits` | Create a video edit |
| `client.Edits.ListOptions(ctx)` | `GET /edits/options` | List edit options |
| `client.Edits.Get(ctx, uid)` | `GET /edits/{uid}` | Get a video edit |
| `client.Edits.Update(ctx, uid, body)` | `PATCH /edits/{uid}` | Update a video edit |
| `client.Edits.Export(ctx, uid)` | `POST /edits/{uid}/export` | Export a video edit |

### Funnels

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Funnels.List(ctx, query)` | `GET /funnels` | List funnels |
| `client.Funnels.Create(ctx, body)` | `POST /funnels` | Create a funnel |
| `client.Funnels.ListTemplates(ctx)` | `GET /funnels/templates` | List funnel templates |
| `client.Funnels.ListForms(ctx)` | `GET /funnels/forms` | List forms to place on steps |
| `client.Funnels.Get(ctx, hash)` | `GET /funnels/{hash}` | Get a funnel |
| `client.Funnels.Update(ctx, hash, body)` | `PATCH /funnels/{hash}` | Update a funnel |
| `client.Funnels.Delete(ctx, hash)` | `DELETE /funnels/{hash}` | Delete a funnel |
| `client.Funnels.GetPreviewLink(ctx, hash)` | `GET /funnels/{hash}/preview-link` | Get the funnel's preview links |
| `client.Funnels.ListSteps(ctx, hash)` | `GET /funnels/{hash}/steps` | List a funnel's steps |
| `client.Funnels.CreateStep(ctx, hash, body)` | `POST /funnels/{hash}/steps` | Add a step |
| `client.Funnels.ReorderSteps(ctx, hash, body)` | `POST /funnels/{hash}/steps/reorder` | Reorder steps |
| `client.Funnels.GetStep(ctx, hash, stepId)` | `GET /funnels/{hash}/steps/{step_id}` | Get a step |
| `client.Funnels.UpdateStep(ctx, hash, stepId, body)` | `PATCH /funnels/{hash}/steps/{step_id}` | Update a step |
| `client.Funnels.DeleteStep(ctx, hash, stepId)` | `DELETE /funnels/{hash}/steps/{step_id}` | Delete a step |
| `client.Funnels.SetStepContent(ctx, hash, stepId, body)` | `PUT /funnels/{hash}/steps/{step_id}/content` | Set a step's page |
| `client.Funnels.GetStats(ctx, hash, query)` | `GET /funnels/{hash}/stats` | Get funnel stats |
| `client.Funnels.ListStepVersions(ctx, hash, stepId)` | `GET /funnels/{hash}/steps/{step_id}/versions` | List a step's versions |
| `client.Funnels.RestoreStepVersion(ctx, hash, stepId, versionId)` | `POST /funnels/{hash}/steps/{step_id}/versions/{version_id}/restore` | Restore a step version |
| `client.Funnels.CopyFromUrls(ctx, body)` | `POST /funnels/copy-from-urls` | Copy a funnel from page addresses |

### Images

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Images.Generate(ctx, body)` | `POST /images/generate` | Generate image |
| `client.Images.List(ctx, query)` | `GET /images` | List images |
| `client.Images.Get(ctx, imageId)` | `GET /images/{image_id}` | Get image |
| `client.Images.Delete(ctx, imageId)` | `DELETE /images/{image_id}` | Delete image |

### Jobs

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Jobs.List(ctx, query)` | `GET /jobs` | List jobs |
| `client.Jobs.Get(ctx, jobId)` | `GET /jobs/{job_id}` | Get job |
| `client.Jobs.Cancel(ctx, jobId, body)` | `POST /jobs/{job_id}/cancel` | Cancel job |

### Logs

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Logs.List(ctx, query)` | `GET /logs` | List developer logs |

### Media

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Media.List(ctx, query)` | `GET /media` | List media |
| `client.Media.Get(ctx, mediaId)` | `GET /media/{media_id}` | Get media |
| `client.Media.Delete(ctx, mediaId)` | `DELETE /media/{media_id}` | Delete media |
| `client.Media.GetUploadUrl(ctx, body)` | `POST /media/upload-url` | Get presigned upload URL |
| `client.Media.ConfirmUpload(ctx, mediaId)` | `POST /media/{media_id}/confirm` | Confirm a presigned upload |
| `client.Media.UploadDirect(ctx, body)` | `POST /media/upload-direct` | Upload a file directly |

### Presentations

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Presentations.Generate(ctx, body)` | `POST /presentations/generate` | Generate presentation |
| `client.Presentations.List(ctx, query)` | `GET /presentations` | List presentations |
| `client.Presentations.Get(ctx, presentationId)` | `GET /presentations/{presentation_id}` | Get presentation |
| `client.Presentations.Delete(ctx, presentationId)` | `DELETE /presentations/{presentation_id}` | Delete presentation |

### Profiles

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Profiles.List(ctx, query)` | `GET /profiles` | List profiles |
| `client.Profiles.Create(ctx, body)` | `POST /profiles` | Create a profile |
| `client.Profiles.Get(ctx, id)` | `GET /profiles/{id}` | Get a profile |
| `client.Profiles.Update(ctx, id, body)` | `PATCH /profiles/{id}` | Update a profile |
| `client.Profiles.Delete(ctx, id, body)` | `DELETE /profiles/{id}` | Delete a profile |
| `client.Profiles.ListAccounts(ctx, id)` | `GET /profiles/{id}/accounts` | List a profile's connected accounts |
| `client.Profiles.Pause(ctx, id)` | `POST /profiles/{id}/pause` | Pause a profile |
| `client.Profiles.Resume(ctx, id)` | `POST /profiles/{id}/resume` | Resume a profile |
| `client.Profiles.CreateConnectLink(ctx, id, body)` | `POST /profiles/{id}/connect-link` | Create a hosted connect link |
| `client.Profiles.CreateConnectUrl(ctx, id, platform, body)` | `POST /profiles/{id}/connect/{platform}` | Get a raw connect URL for one platform |
| `client.Profiles.GetAccountBilling(ctx)` | `GET /me/account-billing` | Account billing summary |

### Reviews

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Reviews.List(ctx, query)` | `GET /reviews` | List reviews |
| `client.Reviews.ReplyTo(ctx, reviewId, body)` | `POST /reviews/{review_id}/reply` | Reply to review |
| `client.Reviews.DeleteReply(ctx, reviewId)` | `DELETE /reviews/{review_id}/reply` | Delete review reply |
| `client.Reviews.Sync(ctx, body)` | `POST /reviews/sync` | Sync reviews |

### SEO

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.SEO.KeywordResearch(ctx, body)` | `POST /seo/keyword-research` | Keyword research |
| `client.SEO.Serp(ctx, body)` | `POST /seo/serp` | Live SERP lookup |
| `client.SEO.YoutubeSerp(ctx, body)` | `POST /seo/youtube-serp` | YouTube search results |
| `client.SEO.YoutubeVideo(ctx, body)` | `POST /seo/youtube-video` | YouTube video details |
| `client.SEO.YoutubeSubtitles(ctx, body)` | `POST /seo/youtube-subtitles` | YouTube video transcript |
| `client.SEO.KeywordDifficulty(ctx, body)` | `POST /seo/keyword-difficulty` | Keyword difficulty |
| `client.SEO.RankedKeywords(ctx, body)` | `POST /seo/ranked-keywords` | Ranked keywords (rank tracking) |
| `client.SEO.DomainOverview(ctx, body)` | `POST /seo/domain-overview` | Domain rank overview |
| `client.SEO.Competitors(ctx, body)` | `POST /seo/competitors` | Organic competitors |
| `client.SEO.BacklinksSummary(ctx, body)` | `POST /seo/backlinks-summary` | Backlink profile summary |
| `client.SEO.Audit(ctx, body)` | `POST /seo/audit` | On-page SEO audit |
| `client.SEO.BacklinkProspects(ctx, body)` | `POST /seo/backlink-prospects` | Backlink prospects (link gap) |
| `client.SEO.ReferringDomains(ctx, body)` | `POST /seo/referring-domains` | Referring domains |
| `client.SEO.BacklinkAnchors(ctx, body)` | `POST /seo/backlink-anchors` | Backlink anchors |
| `client.SEO.SpamScore(ctx, body)` | `POST /seo/spam-score` | Backlink spam score |
| `client.SEO.RankHistory(ctx, body)` | `POST /seo/rank-history` | Historical rank overview |
| `client.SEO.SiteAudit(ctx, body)` | `POST /seo/site-audit` | Deep site audit |
| `client.SEO.BrandLookup(ctx, body)` | `POST /seo/brand-lookup` | AI Visibility: brand lookup |
| `client.SEO.PromptExplorer(ctx, body)` | `POST /seo/prompt-explorer` | AI Visibility: prompt explorer |
| `client.SEO.AiAudit(ctx, body)` | `POST /seo/ai-audit` | AI Visibility Audit (async) |

### Shorts

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Shorts.Generate(ctx, body)` | `POST /shorts/generate` | Generate viral shorts from a long video |
| `client.Shorts.List(ctx, query)` | `GET /shorts` | List shorts jobs |
| `client.Shorts.ListCaptionStyles(ctx)` | `GET /shorts/caption-styles` | List caption styles for shorts |
| `client.Shorts.Get(ctx, uid)` | `GET /shorts/{uid}` | Get shorts job + clips |
| `client.Shorts.ListLanguages(ctx)` | `GET /languages` | List speech languages |

### Social

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Social.ListAccounts(ctx)` | `GET /social/accounts` | List social accounts |
| `client.Social.ListPosts(ctx, query)` | `GET /social/posts` | List social posts |
| `client.Social.CreatePost(ctx, body)` | `POST /social/posts` | Create post (publish immediately) |
| `client.Social.SchedulePost(ctx, body)` | `POST /social/posts/schedule` | Schedule post |
| `client.Social.GetPost(ctx, postId)` | `GET /social/posts/{post_id}` | Get social post |
| `client.Social.UpdatePost(ctx, postId, body)` | `PATCH /social/posts/{post_id}` | Update social post |
| `client.Social.DeletePost(ctx, postId)` | `DELETE /social/posts/{post_id}` | Delete social post |
| `client.Social.UpdateAccount(ctx, accountId, body)` | `PATCH /social/accounts/{account_id}` | Update account |
| `client.Social.DisconnectAccount(ctx, accountId)` | `DELETE /social/accounts/{account_id}` | Disconnect a social account |
| `client.Social.GetAccountHealth(ctx, accountId)` | `GET /social/accounts/{account_id}/health` | Account health |
| `client.Social.GetAccountReconnectUrl(ctx, accountId)` | `GET /social/accounts/{account_id}/reconnect-url` | Account reconnect URL |
| `client.Social.PauseAccount(ctx, accountId)` | `POST /social/accounts/{account_id}/pause` | Pause posting to an account |
| `client.Social.ResumeAccount(ctx, accountId)` | `POST /social/accounts/{account_id}/resume` | Resume posting to an account |
| `client.Social.RetryPost(ctx, postId, body)` | `POST /social/posts/{post_id}/retry` | Retry publishing a post |
| `client.Social.ConnectAccountStatus(ctx, platform)` | `GET /social/connect/{platform}` | Poll headless connection status |
| `client.Social.ConnectAccount(ctx, platform, body)` | `POST /social/connect/{platform}` | Start headless account connection |
| `client.Social.ListQueues(ctx)` | `GET /social/queues` | List queues |
| `client.Social.CreateQueue(ctx, body)` | `POST /social/queues` | Create queue |
| `client.Social.GetQueue(ctx, queueId)` | `GET /social/queues/{queue_id}` | Get queue |
| `client.Social.UpdateQueue(ctx, queueId, body)` | `PUT /social/queues/{queue_id}` | Update queue |
| `client.Social.DeleteQueue(ctx, queueId)` | `DELETE /social/queues/{queue_id}` | Delete queue |
| `client.Social.GetQueueNextSlot(ctx, queueId)` | `GET /social/queues/{queue_id}/next-slot` | Get next open slot |
| `client.Social.PreviewQueueSlots(ctx, queueId, query)` | `GET /social/queues/{queue_id}/preview` | Preview upcoming slots |
| `client.Social.UnpublishPost(ctx, postId, body)` | `POST /social/posts/{post_id}/unpublish` | Unpublish post |
| `client.Social.ValidatePost(ctx, body)` | `POST /social/validate/post` | Validate post content |
| `client.Social.ValidateMedia(ctx, body)` | `POST /social/validate/media` | Validate media URL |
| `client.Social.StopPostRecycle(ctx, postId)` | `DELETE /social/posts/{post_id}/recycle` | Stop recycling |
| `client.Social.BulkSchedulePosts(ctx, body)` | `POST /social/posts/bulk` | Bulk schedule posts |
| `client.Social.ValidateBulkBatch(ctx, body)` | `POST /social/posts/bulk/validate` | Validate a bulk batch |
| `client.Social.BulkAccountHealth(ctx)` | `GET /social/accounts/health` | Bulk account health |
| `client.Social.AccountFollowerStats(ctx, query)` | `GET /social/accounts/follower-stats` | Follower stats |
| `client.Social.TiktokCreatorInfo(ctx, accountId)` | `GET /social/accounts/{account_id}/tiktok/creator-info` | TikTok creator info |
| `client.Social.MoveAccount(ctx, accountId, body)` | `POST /social/accounts/{account_id}/move` | Move account to profile |
| `client.Social.ListAccountGroups(ctx)` | `GET /social/account-groups` | List account groups |
| `client.Social.CreateAccountGroup(ctx, body)` | `POST /social/account-groups` | Create account group |
| `client.Social.GetAccountGroup(ctx, groupId)` | `GET /social/account-groups/{group_id}` | Get account group |
| `client.Social.UpdateAccountGroup(ctx, groupId, body)` | `PUT /social/account-groups/{group_id}` | Update account group |
| `client.Social.DeleteAccountGroup(ctx, groupId)` | `DELETE /social/account-groups/{group_id}` | Delete account group |
| `client.Social.GetConversation(ctx, conversationId)` | `GET /social/conversations/{conversation_id}` | Get conversation |
| `client.Social.UpdateConversation(ctx, conversationId, body)` | `PATCH /social/conversations/{conversation_id}` | Archive / reopen conversation |
| `client.Social.SearchConversations(ctx, query)` | `GET /social/conversations/search` | Search conversations |
| `client.Social.PinterestBoards(ctx, accountId)` | `GET /social/accounts/{account_id}/pinterest/boards` | Pinterest boards |
| `client.Social.CreatePinterestBoard(ctx, accountId, body)` | `POST /social/accounts/{account_id}/pinterest/boards` | Create a Pinterest board |
| `client.Social.YoutubePlaylists(ctx, accountId)` | `GET /social/accounts/{account_id}/youtube/playlists` | YouTube playlists |
| `client.Social.InstagramPublishingLimit(ctx, accountId)` | `GET /social/accounts/{account_id}/instagram/publishing-limit` | Instagram publishing limit |
| `client.Social.GmbPerformance(ctx, accountId, query)` | `GET /social/accounts/{account_id}/gmb/performance` | Google Business performance |
| `client.Social.GmbSearchKeywords(ctx, accountId, query)` | `GET /social/accounts/{account_id}/gmb/search-keywords` | Google Business search keywords |
| `client.Social.RedditSearch(ctx, accountId, query)` | `GET /social/accounts/{account_id}/reddit/search` | Reddit search |
| `client.Social.RedditFeed(ctx, accountId, query)` | `GET /social/accounts/{account_id}/reddit/feed` | Reddit feed |
| `client.Social.RedditSubreddits(ctx, accountId)` | `GET /social/accounts/{account_id}/reddit/subreddits` | Subscribed subreddits |
| `client.Social.RedditSubredditRules(ctx, accountId, subreddit)` | `GET /social/accounts/{account_id}/reddit/subreddits/{subreddit}/rules` | Subreddit rules |
| `client.Social.InstagramStories(ctx, accountId)` | `GET /social/accounts/{account_id}/instagram/stories` | Instagram stories |
| `client.Social.FacebookPostReactions(ctx, accountId, query)` | `GET /social/accounts/{account_id}/facebook/post-reactions` | Facebook post reactions |
| `client.Social.InstagramStoryInsights(ctx, accountId, storyId, query)` | `GET /social/accounts/{account_id}/instagram/stories/{story_id}/insights` | Instagram story insights |
| `client.Social.XRetweet(ctx, accountId, body)` | `POST /social/accounts/{account_id}/x/retweets` | Retweet on X |
| `client.Social.XUnretweet(ctx, accountId, tweetId)` | `DELETE /social/accounts/{account_id}/x/retweets/{tweet_id}` | Undo retweet |
| `client.Social.EditPublishedPost(ctx, postId, body)` | `POST /social/posts/{post_id}/edit` | Edit published post |
| `client.Social.UpdatePostMetadata(ctx, postId, body)` | `POST /social/posts/{post_id}/update-metadata` | Update YouTube metadata |
| `client.Social.GetPostYoutubeMetadata(ctx, postId)` | `GET /social/posts/{post_id}/youtube-metadata` | Get YouTube metadata |
| `client.Social.SyncExternalPosts(ctx, body)` | `POST /social/posts/sync-external` | Sync external posts |
| `client.Social.AccountInsights(ctx, accountId)` | `GET /social/accounts/{account_id}/insights` | Live account insights |
| `client.Social.GmbLocations(ctx, accountId, query)` | `GET /social/accounts/{account_id}/gmb/locations` | List Google locations |
| `client.Social.GmbLocation(ctx, accountId, query)` | `GET /social/accounts/{account_id}/gmb/location` | Get business info |
| `client.Social.GmbUpdateLocation(ctx, accountId, body)` | `PATCH /social/accounts/{account_id}/gmb/location` | Update business info |
| `client.Social.GmbAttributes(ctx, accountId)` | `GET /social/accounts/{account_id}/gmb/attributes` | Get attributes |
| `client.Social.GmbUpdateAttributes(ctx, accountId, body)` | `PUT /social/accounts/{account_id}/gmb/attributes` | Update attributes |
| `client.Social.GmbAttributeMetadata(ctx, accountId)` | `GET /social/accounts/{account_id}/gmb/attributes/metadata` | Available attributes |
| `client.Social.GmbMedia(ctx, accountId)` | `GET /social/accounts/{account_id}/gmb/media` | List media |
| `client.Social.GmbCreateMedia(ctx, accountId, body)` | `POST /social/accounts/{account_id}/gmb/media` | Add photo |
| `client.Social.GmbDeleteMedia(ctx, accountId, body)` | `DELETE /social/accounts/{account_id}/gmb/media` | Delete media |
| `client.Social.GmbFoodMenus(ctx, accountId)` | `GET /social/accounts/{account_id}/gmb/food-menus` | Get food menus |
| `client.Social.GmbUpdateFoodMenus(ctx, accountId, body)` | `PUT /social/accounts/{account_id}/gmb/food-menus` | Update food menus |
| `client.Social.GmbPlaceActions(ctx, accountId)` | `GET /social/accounts/{account_id}/gmb/place-actions` | List place-action links |
| `client.Social.GmbCreatePlaceAction(ctx, accountId, body)` | `POST /social/accounts/{account_id}/gmb/place-actions` | Create place-action link |
| `client.Social.GmbUpdatePlaceAction(ctx, accountId, body)` | `PATCH /social/accounts/{account_id}/gmb/place-actions` | Update place-action link |
| `client.Social.GmbDeletePlaceAction(ctx, accountId, body)` | `DELETE /social/accounts/{account_id}/gmb/place-actions` | Delete place-action link |
| `client.Social.GmbVerifications(ctx, accountId)` | `GET /social/accounts/{account_id}/gmb/verifications` | List verifications |
| `client.Social.GmbVerificationOptions(ctx, accountId, body)` | `POST /social/accounts/{account_id}/gmb/verifications/options` | Verification options |
| `client.Social.RedditSubredditInfo(ctx, accountId, subreddit)` | `GET /social/accounts/{account_id}/reddit/subreddits/{subreddit}` | Subreddit info + eligibility |
| `client.Social.XMentions(ctx, accountId, query)` | `GET /social/accounts/{account_id}/x/mentions` | X mentions |
| `client.Social.SendTypingIndicator(ctx, conversationId)` | `POST /social/conversations/{conversation_id}/typing` | Typing indicator |
| `client.Social.CommentPrivateReply(ctx, commentId, body)` | `POST /social/comments/{comment_id}/private-reply` | Private reply (comment-to-DM) |
| `client.Social.GetMessengerMenu(ctx, accountId)` | `GET /social/accounts/{account_id}/messenger/menu` | Get Messenger menu |
| `client.Social.SetMessengerMenu(ctx, accountId, body)` | `PUT /social/accounts/{account_id}/messenger/menu` | Set Messenger menu |
| `client.Social.DeleteMessengerMenu(ctx, accountId)` | `DELETE /social/accounts/{account_id}/messenger/menu` | Delete Messenger menu |
| `client.Social.GetIceBreakers(ctx, accountId)` | `GET /social/accounts/{account_id}/instagram/ice-breakers` | Get ice breakers |
| `client.Social.SetIceBreakers(ctx, accountId, body)` | `PUT /social/accounts/{account_id}/instagram/ice-breakers` | Set ice breakers |
| `client.Social.DeleteIceBreakers(ctx, accountId)` | `DELETE /social/accounts/{account_id}/instagram/ice-breakers` | Delete ice breakers |
| `client.Social.FacebookPageInsights(ctx, accountId, query)` | `GET /social/accounts/{account_id}/facebook/page-insights` | Facebook page insights |
| `client.Social.InstagramAudience(ctx, accountId, query)` | `GET /social/accounts/{account_id}/instagram/audience` | Instagram audience demographics |
| `client.Social.ConnectOptions(ctx, accountId)` | `GET /social/accounts/{account_id}/connect-options` | Connection target options |
| `client.Social.ConnectSelect(ctx, accountId, body)` | `POST /social/accounts/{account_id}/connect-select` | Select connection target |
| `client.Social.GetFacebookPage(ctx, accountId)` | `GET /social/accounts/{account_id}/facebook/page` | Get Facebook page details |
| `client.Social.UpdateFacebookPage(ctx, accountId, body)` | `PATCH /social/accounts/{account_id}/facebook/page` | Update Facebook page details |
| `client.Social.GetFacebookPageSettings(ctx, accountId)` | `GET /social/accounts/{account_id}/facebook/page/settings` | Get Facebook page settings |
| `client.Social.UpdateFacebookPageSettings(ctx, accountId, body)` | `PATCH /social/accounts/{account_id}/facebook/page/settings` | Update Facebook page settings |
| `client.Social.SetFacebookPagePicture(ctx, accountId, body)` | `POST /social/accounts/{account_id}/facebook/page/picture` | Set Facebook page profile picture |
| `client.Social.SetFacebookPageCover(ctx, accountId, body)` | `POST /social/accounts/{account_id}/facebook/page/cover` | Set Facebook page cover photo |
| `client.Social.ListCommunityAuthors(ctx, accountId, query)` | `GET /social/accounts/{account_id}/community/authors` | Community authors |
| `client.Social.GetCommunityLimits(ctx, accountId)` | `GET /social/accounts/{account_id}/community/limits` | Community planner limits |
| `client.Social.GetFacebookReelLimit(ctx, accountId)` | `GET /social/accounts/{account_id}/facebook/reel-limit` | Get Facebook Reel limit |
| `client.Social.UpdateYoutubePlaylist(ctx, accountId, playlistId, body)` | `PATCH /social/accounts/{account_id}/youtube/playlists/{playlist_id}` | Update a YouTube playlist |
| `client.Social.ListMentions(ctx, accountId, query)` | `GET /social/accounts/{account_id}/mentions` | List mentions |
| `client.Social.ReplyToMention(ctx, accountId, mentionId, body)` | `POST /social/accounts/{account_id}/mentions/{mention_id}/reply` | Reply to a mention |
| `client.Social.ListRedditFlairs(ctx, accountId, subreddit)` | `GET /social/accounts/{account_id}/reddit/subreddits/{subreddit}/flairs` | List subreddit post flairs |

### URLs

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.URLs.Shorten(ctx, body)` | `POST /urls/shorten` | Shorten URL |
| `client.URLs.List(ctx, query)` | `GET /urls` | List short URLs |
| `client.URLs.Get(ctx, urlId)` | `GET /urls/{url_id}` | Get short URL |
| `client.URLs.Delete(ctx, urlId)` | `DELETE /urls/{url_id}` | Delete short URL |
| `client.URLs.GetStats(ctx, urlId)` | `GET /urls/{url_id}/stats` | Get short URL stats |
| `client.URLs.UpdateShort(ctx, id, body)` | `PATCH /urls/{id}` | Update a short URL |

### Videos

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Videos.ListModels(ctx)` | `GET /videos/models` | List available video models |
| `client.Videos.Generate(ctx, body)` | `POST /videos/generate` | Generate video |
| `client.Videos.List(ctx, query)` | `GET /videos` | List videos |
| `client.Videos.Get(ctx, videoId)` | `GET /videos/{video_id}` | Get video |
| `client.Videos.Delete(ctx, videoId)` | `DELETE /videos/{video_id}` | Delete video |
| `client.Videos.GenerateHook(ctx, body)` | `POST /videos/hook` | Generate a viral hook line |
| `client.Videos.SuggestBroll(ctx, body)` | `POST /videos/broll-suggest` | Suggest B-roll moments |
| `client.Videos.SuggestEmphasis(ctx, body)` | `POST /videos/emphasis` | Suggest on-screen emphasis |
| `client.Videos.GenerateViralThumbnail(ctx, body)` | `POST /videos/viral-thumbnail` | Generate a viral thumbnail |

### Webhooks

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Webhooks.List(ctx)` | `GET /webhooks` | List webhooks |
| `client.Webhooks.Create(ctx, body)` | `POST /webhooks` | Create webhook |
| `client.Webhooks.Update(ctx, id, body)` | `PUT /webhooks/{id}` | Update webhook |
| `client.Webhooks.Delete(ctx, id)` | `DELETE /webhooks/{id}` | Delete webhook |
| `client.Webhooks.ListLogs(ctx, query)` | `GET /webhooks/logs` | List webhook delivery logs |
| `client.Webhooks.Test(ctx, id)` | `POST /webhooks/{id}/test` | Send test webhook |
| `client.Webhooks.ReplayDelivery(ctx, id)` | `POST /webhooks/deliveries/{id}/replay` | Replay a webhook delivery |

### Websites

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Websites.List(ctx, query)` | `GET /websites` | List websites |
| `client.Websites.Create(ctx, body)` | `POST /websites` | Create a website |
| `client.Websites.ListTemplates(ctx)` | `GET /websites/templates` | List website templates |
| `client.Websites.ListForms(ctx)` | `GET /websites/forms` | List forms to place on pages |
| `client.Websites.Get(ctx, hash)` | `GET /websites/{hash}` | Get a website |
| `client.Websites.Update(ctx, hash, body)` | `PATCH /websites/{hash}` | Update a website |
| `client.Websites.Delete(ctx, hash)` | `DELETE /websites/{hash}` | Delete a website |
| `client.Websites.GetPreviewLink(ctx, hash)` | `GET /websites/{hash}/preview-link` | Get the website's preview links |
| `client.Websites.ListPages(ctx, hash)` | `GET /websites/{hash}/pages` | List a website's pages |
| `client.Websites.CreatePage(ctx, hash, body)` | `POST /websites/{hash}/pages` | Add a page |
| `client.Websites.ReorderPages(ctx, hash, body)` | `POST /websites/{hash}/pages/reorder` | Reorder pages |
| `client.Websites.GetPage(ctx, hash, pageId)` | `GET /websites/{hash}/pages/{page_id}` | Get a page |
| `client.Websites.UpdatePage(ctx, hash, pageId, body)` | `PATCH /websites/{hash}/pages/{page_id}` | Update a page |
| `client.Websites.DeletePage(ctx, hash, pageId)` | `DELETE /websites/{hash}/pages/{page_id}` | Delete a page |
| `client.Websites.SetPageContent(ctx, hash, pageId, body)` | `PUT /websites/{hash}/pages/{page_id}/content` | Set a page's page |
| `client.Websites.SetHomePage(ctx, hash, pageId)` | `POST /websites/{hash}/pages/{page_id}/home` | Make a page the home page |

### WhatsApp

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.WhatsApp.SendWhatsAppMessage(ctx, body)` | `POST /whatsapp/messages` | Send a WhatsApp message |
| `client.WhatsApp.ListWhatsAppTemplates(ctx, query)` | `GET /whatsapp/templates` | List message templates |
| `client.WhatsApp.CreateWhatsAppTemplate(ctx, body)` | `POST /whatsapp/templates` | Create a message template |
| `client.WhatsApp.GetWhatsAppBusinessProfile(ctx, query)` | `GET /whatsapp/business-profile` | Get business profile |
| `client.WhatsApp.UpdateWhatsAppBusinessProfile(ctx, body)` | `PATCH /whatsapp/business-profile` | Update business profile |
| `client.WhatsApp.ListWhatsAppPhoneNumbers(ctx, query)` | `GET /whatsapp/phone-numbers` | List phone numbers |
| `client.WhatsApp.ListWhatsAppFlows(ctx, query)` | `GET /whatsapp/flows` | List flows |
| `client.WhatsApp.CreateWhatsAppFlow(ctx, body)` | `POST /whatsapp/flows` | Create a flow |
| `client.WhatsApp.GetWhatsAppFlow(ctx, flowId, query)` | `GET /whatsapp/flows/{flow_id}` | Get flow |
| `client.WhatsApp.UpdateWhatsAppFlow(ctx, flowId, body)` | `PATCH /whatsapp/flows/{flow_id}` | Update flow |
| `client.WhatsApp.DeleteWhatsAppFlow(ctx, flowId, query)` | `DELETE /whatsapp/flows/{flow_id}` | Delete flow |
| `client.WhatsApp.GetWhatsAppFlowJson(ctx, flowId, query)` | `GET /whatsapp/flows/{flow_id}/json` | Get flow JSON asset |
| `client.WhatsApp.UploadWhatsAppFlowJson(ctx, flowId, body)` | `PUT /whatsapp/flows/{flow_id}/json` | Upload flow JSON |
| `client.WhatsApp.GetWhatsAppFlowPreview(ctx, flowId, query)` | `GET /whatsapp/flows/{flow_id}/preview` | Get flow preview URL |
| `client.WhatsApp.PublishWhatsAppFlow(ctx, flowId, body)` | `POST /whatsapp/flows/{flow_id}/publish` | Publish flow |
| `client.WhatsApp.DeprecateWhatsAppFlow(ctx, flowId, body)` | `POST /whatsapp/flows/{flow_id}/deprecate` | Deprecate flow |
| `client.WhatsApp.GetWhatsAppBlockedUsers(ctx, query)` | `GET /whatsapp/block-users` | List blocked users |
| `client.WhatsApp.BlockWhatsAppUsers(ctx, body)` | `POST /whatsapp/block-users` | Block users |
| `client.WhatsApp.UnblockWhatsAppUsers(ctx, body)` | `DELETE /whatsapp/block-users` | Unblock users |
| `client.WhatsApp.ListWhatsAppSandboxSessions(ctx)` | `GET /whatsapp/sandbox/sessions` | List your sandbox sessions |
| `client.WhatsApp.CreateWhatsAppSandboxSession(ctx, body)` | `POST /whatsapp/sandbox/sessions` | Start a sandbox activation |
| `client.WhatsApp.DeleteWhatsAppSandboxSession(ctx, sessionId)` | `DELETE /whatsapp/sandbox/sessions/{session_id}` | Revoke a sandbox session |
| `client.WhatsApp.SendWhatsAppSandboxMessage(ctx, sessionId)` | `POST /whatsapp/sandbox/sessions/{session_id}/send` | Send the sandbox template |
| `client.WhatsApp.GetWhatsAppNumberBridgeStatus(ctx, senderId)` | `GET /whatsapp/numbers/{sender_id}/bridge` | Bridge status |
| `client.WhatsApp.StartWhatsAppNumberBridge(ctx, senderId)` | `POST /whatsapp/numbers/{sender_id}/bridge` | Bridge an owned number onto WhatsApp |
| `client.WhatsApp.RequestWhatsAppNumberBridgeCode(ctx, senderId, body)` | `POST /whatsapp/numbers/{sender_id}/bridge/request-code` | Request a verification code |
| `client.WhatsApp.VerifyWhatsAppNumberBridge(ctx, senderId, body)` | `POST /whatsapp/numbers/{sender_id}/bridge/verify` | Submit the verification code |
| `client.WhatsApp.GetTemplate(ctx, name, query)` | `GET /whatsapp/templates/{name}` | Get a WhatsApp template |
| `client.WhatsApp.UpdateTemplate(ctx, name, body)` | `PATCH /whatsapp/templates/{name}` | Update a WhatsApp template |
| `client.WhatsApp.DeleteTemplate(ctx, name, query)` | `DELETE /whatsapp/templates/{name}` | Delete a WhatsApp template |
| `client.WhatsApp.UpdateProfilePhoto(ctx, body)` | `POST /whatsapp/business-profile/photo` | Set the WhatsApp profile photo |
| `client.WhatsApp.GetDisplayName(ctx, query)` | `GET /whatsapp/business-profile/display-name` | Get the WhatsApp display name |
| `client.WhatsApp.UpdateDisplayName(ctx, body)` | `POST /whatsapp/business-profile/display-name` | Request a WhatsApp display-name change |
| `client.WhatsApp.ListTemplateLibrary(ctx, query)` | `GET /whatsapp/template-library` | Browse the shared template library |
| `client.WhatsApp.CreateTemplateFromLibrary(ctx, body)` | `POST /whatsapp/templates/from-library` | Adopt a library template |

### Workspaces

| Method | Endpoint | Description |
| --- | --- | --- |
| `client.Workspaces.List(ctx)` | `GET /workspaces` | List workspaces (sub-accounts) |
| `client.Workspaces.Create(ctx, body)` | `POST /workspaces` | Create a workspace (sub-account) |
| `client.Workspaces.BulkAction(ctx, body)` | `POST /workspaces/bulk` | Bulk sub-account action |
| `client.Workspaces.Get(ctx, id)` | `GET /workspaces/{id}` | Get a workspace (sub-account) |
| `client.Workspaces.Delete(ctx, id, body)` | `DELETE /workspaces/{id}` | Delete a workspace (sub-account) |
| `client.Workspaces.DisableSaas(ctx, id, body)` | `POST /workspaces/{id}/disable-saas` | Disable SaaS mode for a workspace |
| `client.Workspaces.Pause(ctx, id)` | `POST /workspaces/{id}/pause` | Pause (suspend) a workspace |
| `client.Workspaces.Resume(ctx, id)` | `POST /workspaces/{id}/resume` | Resume a paused workspace |
| `client.Workspaces.GetSubscription(ctx, id)` | `GET /workspaces/{id}/subscription` | Get a sub-account's subscription |
| `client.Workspaces.GetWallet(ctx, id)` | `GET /workspaces/{id}/wallet` | Get a sub-account's wallet balance |
| `client.Workspaces.ListSaasPlans(ctx)` | `GET /saas/plans` | List SaaS plans |
| `client.Workspaces.GetSaasPlan(ctx, id)` | `GET /saas/plans/{id}` | Get a SaaS plan |
<!-- END GENERATED REFERENCE -->

## Regeneration

This SDK is generated from the [SmartlyQ OpenAPI spec](https://docs.smartlyq.com). When the spec changes, CI regenerates the client, README, and tests, bumps the version, tags a release, and Go module proxies pick it up automatically.

## License

MIT
