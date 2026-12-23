# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.19.4, 2026-12-23

- Changed the doc comment on `CreateSandboxGroupCredential` and `CreateSandboxGroupCredentialWithBody`. It no longer says the call requires an admin. This covers the methods on `Client`, `ClientWithResponses`, `ClientInterface` and `ClientWithResponsesInterface`, including the `...WithResponse` variants. No types or signatures change.
- Generated from spec version 1.0.0.

## v0.19.3, 2026-12-19

- Changed the doc comment on the `ServiceLinks` field of the build source responses. It now says the list leaves out PR previews. This covers `ListBuildSourcesResponse.JSON200`, `CreateBuildSourceResponse.JSON201`, `GetBuildSourceResponse.JSON200` and `UpdateBuildSourceResponse.JSON200`, and the matching `Parse...Response` functions. No types or signatures change.
- Generated from spec version 1.0.0.

## v0.19.2, 2026-12-18

- Added the sandbox plan values `16c32g`, `32c64g` and `32c128g`, as new `...Plan0SandboxPlan16c32g`, `...Plan0SandboxPlan32c64g` and `...Plan0SandboxPlan32c128g` constants for `CreateSandboxJSONBody`, `CreateSandbox201JSONResponseBody`, `RetrieveSandbox200JSONResponseBody`, `CreateSandboxSnapshot202JSONResponseBody`, `RetrieveSandboxSnapshot200JSONResponseBody`, `SandboxWithCursor` and `SandboxSnapshotWithCursor`.
- Added `JSON404` and `GetJSON404` to `GetTaskRunsCompletedResponse` and `GetTaskRunsQueuedResponse`. The client now parses a `404` JSON body into `N404NotFound`.
- Changed the doc comment on the task runs `Resource` query parameter. It now takes workflow IDs, which are summed and must share one workspace and region.
- Added doc comments on the `IpAllowList` environment field (Enterprise and Scale workspaces) and a note on custom Debian and Ubuntu images that need `https://` apt sources under an `allow-list` network policy.

## v0.19.1, 2026-12-16

- Updated the doc comments on `UpdateEnvironment`, `UpdateEnvironmentWithBody` and their `...WithResponse` variants. They now say that enabling environment protection or network isolation requires Pro or higher, and that requests failing this plan check return `403`.

## v0.19.0, 2026-12-15

- Added sandbox port methods to `ClientInterface`: `ListSandboxPorts`, `RetrieveSandboxPort`, `ExposeSandboxPort` and `HideSandboxPort`, with matching `...WithResponse` methods on `ClientWithResponsesInterface`.
- Added an optional `ExposedPorts` field to the `CreateSandboxResponse.JSON201` and `RetrieveSandboxResponse.JSON200` bodies.
- Changed `GetBandwidthSourcesResponse.JSON200` to a list of series with `Labels`, `Unit` and `Values`. It no longer has a `Data` wrapper. Removed the `GetBandwidthSources200JSONResponseBodyDataLabelsTrafficSource` types.
- Changed `AddHeadersResponse.JSON201` to `*Header` and `PatchRouteResponse.JSON200` to `*Route`, dropping the wrapper structs.
- Removed the `JSON406` fields and `GetJSON406` methods from the header and route responses, such as `AddRouteResponse`, `ListRoutesResponse` and `PutRoutesResponse`.
- Removed `JSON201` from `AddOrUpdateSecretFileResponse`, `AddOrUpdateBuildSourceSecretFileResponse` and `ListSnapshotsResponse`, and `JSON200` from `PreviewServiceResponse`.
- Removed the `EnvGroupMeta` fields `Id`, `Name`, `OwnerId`, `EnvironmentId`, `ServiceLinks`, `CreatedAt` and `UpdatedAt`. Added `Cursor` and `EnvGroup`, and the `EnvGroupWithCursor` type.
- Removed `EndTime`, `StartTime` and `ResolutionSeconds` from `ListPathFilterValuesParams`.
- Added `Error`, `Input` and `Results` to the `CreateTaskResponse.JSON202` body, and `QueuedServices` to `TriggerBuildSourceBuildResponse.JSON201`.
- Added `Headers429` and 429 header types to the metrics responses, such as `GetCpuResponse429Headers`. Added audit log event types such as `AuditLogEventCreateCustomDomainEvent` and edge cache `EventTypeParam` constants.
- Generated from spec version 1.0.0.

## v0.18.2, 2026-12-12

- Added an optional `MinorVersion` field (`*string`) to `Postgres` and `PostgresDetail`. Existing callers compile and behave the same.
- Generated from spec version 1.0.0.

## v0.18.1, 2026-12-11

- Added an optional `PasswordEncryption` field (`*string`) to `Postgres`, `PostgresDetail` and `PostgresPATCHInput`. On `Postgres` and `PostgresDetail` it holds the configured default for future password changes. On `PostgresPATCHInput` it switches that default to SCRAM and runs immediate maintenance on the primary and its read replicas.
- Raised the minimum Go version in `go.mod` to 1.26.12, which fixes three standard library `net/http` vulnerabilities (GO-2026-7052, GO-2026-7051 and GO-2026-7049) that `govulncheck` reported. The development image `Dockerfile.dev` uses the same Go version.
- Generated from spec version 1.0.0.

## v0.18.0, 2026-12-10

- Added the `LinkServicesToBuildSource` endpoint. It adds `(*Client).LinkServicesToBuildSource`, `(*Client).LinkServicesToBuildSourceWithBody`, `(*ClientWithResponses).LinkServicesToBuildSourceWithResponse`, `NewLinkServicesToBuildSourceRequest`, `ParseLinkServicesToBuildSourceResponse`, `LinkServicesToBuildSourceJSONBody` (with `DeployServiceScope`), `LinkServicesToBuildSourceJSONRequestBody` and `LinkServicesToBuildSourceResponse`.
- Added seven Postgres metrics endpoints: `GetPostgresDatabaseSize`, `GetPostgresLoad`, `GetPostgresReplicationSlotActive`, `GetPostgresReplicationSlotLag`, `GetPostgresReplicationSlotRetainedWal`, `GetPostgresTransactionIdExhaustion` and `GetPostgresTransactionIdExhaustionLimit`. Each has a `Client` method, a `WithResponse` method, a `New...Request` function, a `Parse...Response` function and `...Params` and `...Response` types.
- Added the new methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that implements these interfaces, such as a mock, must change.
- Added optional `Project`, `Environment` and `Region` fields (`*string`) to `ListTaskRunsParams` to filter task runs.
- Added the `workflow_version_ended` webhook event, with constants such as `WebhookEventWithCursorWebhookEventEventTypeWorkflowVersionEnded`, `WebhookWithCursorWebhookEventFilterWorkflowVersionEnded` and the matching create, update and retrieve webhook filter constants.
- Added `RetrieveEvent200JSONResponseBodyDetails3` with `AsRetrieveEvent200JSONResponseBodyDetails3`, `FromRetrieveEvent200JSONResponseBodyDetails3` and `MergeRetrieveEvent200JSONResponseBodyDetails3` on `RetrieveEvent200JSONResponseBody_Details`.
- Added the `session` value `ExecutionWithCursorExecutionOperationSession` and `RetrieveSandboxExecution200JSONResponseBodyOperationSession`, plus audit log event constants `AuditLogEventCreateSandboxCredentialEvent`, `AuditLogEventUpdateSandboxCredentialEvent`, `AuditLogEventDeleteSandboxCredentialEvent` and `AuditLogEventRestoreSandboxCredentialEvent`.
- Generated from spec version 1.0.0.

## v0.17.0, 2026-12-03

- Added the `StopSandboxExecution` endpoint, `POST /sandboxes/{sandboxId}/execs/{execId}/stop`. It stops a running command without terminating the sandbox. It is idempotent when the command has already finished, and it can't stop file-transfer executions. It adds `(*Client).StopSandboxExecution`, `(*ClientWithResponses).StopSandboxExecutionWithResponse`, `NewStopSandboxExecutionRequest`, `ParseStopSandboxExecutionResponse`, `StopSandboxExecutionParams` (with an optional `OwnerId`), `StopSandboxExecutionResponse` and `StopSandboxExecutionResponse429Headers`.
- Added `StopSandboxExecution` to `ClientInterface` and `StopSandboxExecutionWithResponse` to `ClientWithResponsesInterface`. Code that implements these interfaces, such as a mock, must change.
- Added an optional `CommitId` field (`*string`) to `WorkflowVersionWithCursor.WorkflowVersion` and to the 200 response of `GetWorkflowVersion`. It holds the Git commit ID used to build the version and is omitted for image-backed versions. This changes the anonymous struct type of `WorkflowVersionWithCursor.WorkflowVersion`, `GetWorkflowVersionResponse.JSON200` and `GetJSON200`. Code that assigns them to a variable of the old struct type must change.
- `CreateWorkflowVersionResponse` now decodes a 201 response into the new `JSON201` field and `GetJSON201` method. The status values are the new `CreateWorkflowVersion201JSONResponseBodyStatus` constants `...StatusBuildFailed`, `...StatusBuilding`, `...StatusCreated`, `...StatusReady`, `...StatusRegistering` and `...StatusRegistrationFailed`.
- Generated from spec version 1.0.0.

## v0.16.1, 2026-12-02

- Added the `N400TaskRunMetricsBadRequest` type, an alias of `Error`, for 400 responses from the task run metrics endpoints.
- `GetTaskRunsCompletedResponse.JSON400`, `GetTaskRunsQueuedResponse.JSON400` and their `GetJSON400` methods now use `N400TaskRunMetricsBadRequest`. It is an alias of `Error`, as `N400BadRequest` is, so existing callers still compile.
- Doc comment only: `CreateSandboxJSONBody.IdleTimeoutSeconds` now documents a minimum of 60 seconds for positive values, down from 300.
- Generated from spec version 1.0.0.

## v0.16.0, 2026-12-01

- Added the `DeliverFlowRunSignal` endpoint, `POST /flow-runs/{flowRunId}/signals/{channelName}`. It delivers a signal to an active flow run on a channel. The API returns 404 if the flow run doesn't exist and 409 if it has finished. It adds `(*Client).DeliverFlowRunSignal`, `(*Client).DeliverFlowRunSignalWithBody`, `(*ClientWithResponses).DeliverFlowRunSignalWithResponse`, `(*ClientWithResponses).DeliverFlowRunSignalWithBodyWithResponse`, `NewDeliverFlowRunSignalRequest`, `NewDeliverFlowRunSignalRequestWithBody`, `ParseDeliverFlowRunSignalResponse`, `DeliverFlowRunSignalResponse` and `DeliverFlowRunSignalResponse429Headers`.
- Added the body types `DeliverFlowRunSignalJSONBody` and `DeliverFlowRunSignalJSONRequestBody`. The optional `Payload` field (`*json.RawMessage`) holds a JSON value up to 250 KB. Omit it or send null to deliver a signal with no value.
- Added `DeliverFlowRunSignal` and `DeliverFlowRunSignalWithBody` to `ClientInterface`, and `DeliverFlowRunSignalWithResponse` and `DeliverFlowRunSignalWithBodyWithResponse` to `ClientWithResponsesInterface`. Code that implements these interfaces, such as a mock, must change.
- Generated from spec version 1.0.0.

## v0.15.0, 2026-11-24

- Added an optional `Deploy` field to `TriggerBuildSourceBuildJSONBody` and `TriggerBuildSourceBuildJSONRequestBody`. Its `ServiceScope` picks which linked services the build deploys to, and `ServiceIds` lists the services when the scope is `custom`.
- Added the `TriggerBuildSourceBuildJSONBodyDeployServiceScope` type with the values `TriggerBuildSourceBuildJSONBodyDeployServiceScopeAutodeployOnly`, `TriggerBuildSourceBuildJSONBodyDeployServiceScopeCustom` and `TriggerBuildSourceBuildJSONBodyDeployServiceScopeNone`.
- Added `Deploys` (deploy ID and service ID for each deploy the build started) and `SkippedServices` (service ID and reason) to the 201 response body. This changes the anonymous struct type of `TriggerBuildSourceBuildResponse.JSON201` and `GetJSON201`. Code that assigns it to a variable of the old struct type must change.
- Added the `TriggerBuildSourceBuild201JSONResponseBodySkippedServicesReason` type with the values `TriggerBuildSourceBuild201JSONResponseBodySkippedServicesReasonDeploysShutOff` and `TriggerBuildSourceBuild201JSONResponseBodySkippedServicesReasonSuspended`.
- Doc comment only: the `TriggerBuildSourceBuild` docs now say that by default every linked service with autodeploy on is deployed, and that `deploy.serviceScope` overrides this.
- Generated from spec version 1.0.0.

## v0.14.0, 2026-11-21

- Changed `Resource` on `ListLogsParams`, `ListLogsValuesParams` and `SubscribeLogsParams` from `[]string` to `*[]string`. It is now optional and omitted when nil, and is required only when `Project` is not set. Callers that read or set these fields must change.
- Added optional `Project`, `Environment` and `Region` fields (`*string`) to `ListLogsParams`, `ListLogsValuesParams` and `SubscribeLogsParams`. `Project` queries all resources in a project. `Environment` requires `Project`. `Region` requires `Project`.
- Added the same optional `Project`, `Environment` and `Region` query fields to the params types of the metrics endpoints: `GetCpuParams`, `GetCpuLimitParams`, `GetCpuTargetParams`, `GetMemoryParams`, `GetMemoryLimitParams`, `GetMemoryTargetParams`, `GetInstanceCountParams`, `GetHttpRequestsParams`, `GetHttpLatencyParams`, `GetBandwidthParams`, `GetBandwidthSourcesParams`, `GetActiveConnectionsParams`, `GetDiskUsageParams`, `GetDiskCapacityParams` and `GetReplicationLagParams`. The filter value endpoints `ListApplicationFilterValuesParams`, `ListHttpFilterValuesParams` and `ListPathFilterValuesParams` get them too.
- Added `JSON404` and `GetJSON404` to the response types of those metrics and filter value endpoints, for example `GetCpuResponse` and `ListPathFilterValuesResponse`.
- Added the `N400MetricsBadRequest` type, an alias of `Error`.
- Generated from spec version 1.0.0.

## v0.13.0, 2026-11-20

- Added the `SuspendSandbox` endpoint, `POST /sandboxes/{sandboxId}/suspend`. It suspends a running sandbox and returns HTTP 202. The next connection resumes the sandbox. It adds `(*Client).SuspendSandbox`, `(*ClientWithResponses).SuspendSandboxWithResponse`, `NewSuspendSandboxRequest`, `ParseSuspendSandboxResponse`, `SuspendSandboxParams` (with an optional `OwnerId`), `SuspendSandboxResponse` and `SuspendSandboxResponse429Headers`.
- Added `SuspendSandbox` to `ClientInterface` and `SuspendSandboxWithResponse` to `ClientWithResponsesInterface`. Code that implements these interfaces, such as a mock, must change.
- Generated from spec version 1.0.0.

## v0.12.0, 2026-11-18

- Changed the `AddResourcesToEnvironment` response from HTTP 200 to HTTP 201. `AddResourcesToEnvironmentResponse.JSON200` and `GetJSON200` are removed and replaced by `JSON201` and `GetJSON201`. `ParseAddResourcesToEnvironmentResponse` now decodes the body only on status 201. Callers that read `JSON200` must change.
- Added an optional `EnvironmentId` field (`*string`) to `CreateSandboxGroupJSONBody`, and so to `CreateSandboxGroupJSONRequestBody`. It creates the sandbox group in that environment. Creating a group in a protected environment requires an admin.
- Doc comment only: `EnvironmentId` on the sandbox group response types now says it is null when the group isn't in a project, and that you move a group with `/environments/{environmentId}/resources`.

## v0.11.0, 2026-11-17

- Changed `EnvGroup.EnvVars` from `[]EnvVar` to `*[]EnvVar` and `EnvGroup.SecretFiles` from `[]SecretFile` to `*[]SecretFile`. Both are now optional in JSON and omitted when nil. Callers that read or set these fields must change.
- Added the `GetFlowRunStepAttempt` endpoint, `GET /flow-runs/{flowRunId}/steps/{stepSeq}/attempts/{attempt}`. It adds `(*Client).GetFlowRunStepAttempt`, `(*ClientWithResponses).GetFlowRunStepAttemptWithResponse`, `NewGetFlowRunStepAttemptRequest`, `ParseGetFlowRunStepAttemptResponse`, `GetFlowRunStepAttemptParams` (with `StepKey`), `GetFlowRunStepAttemptResponse` and `GetFlowRunStepAttemptResponse429Headers`.
- Added `GetFlowRunStepAttempt` to `ClientInterface` and `GetFlowRunStepAttemptWithResponse` to `ClientWithResponsesInterface`. Code that implements these interfaces, such as a mock, must change.
- Added `GetFlowRunStepParams.IncludeAttempts`, a `*bool` sent as the `includeAttempts` query parameter.
- Added an optional `FailedAttempts` field to the 200 response of `GetFlowRunStep`. Each entry has `Attempt`, `CompletedAt`, `FlowAttempt`, `RetryAt` and `StartedAt`. This changes the anonymous struct type of `GetFlowRunStepResponse.JSON200` and `GetJSON200`.
- Generated from spec version 1.0.0.

## v0.10.1, 2026-11-14

- Added a `build` log filter. `ListLogsParams.Build`, `SubscribeLogsParams.Build` and `ListLogsValuesParams.Build` are `*[]string` fields that filter logs by build ID, such as a service build or a sandbox image build. The generated request builders send it as the `build` query parameter.
- Added the label name constants `Logs200ResponseLogsLabelsNameBuild`, `ListLogs200JSONResponseBodyLogsLabelsNameBuild` and `SubscribeLogs101JSONResponseBodyLabelsNameBuild`. `Valid` now accepts `build` on each type.
- Doc comment only: `CreateSandboxBuildJSONBody.Name` now says a name can't start with `sbb-`, the prefix reserved for build IDs.
- Doc comments on several sandbox types, such as `ExecutionWithCursor`, `SandboxBuildWithCursor` and `CreateSandboxGroupCredentialJSONBody`, are now on one line each instead of wrapped. No text change.

## v0.10.0, 2026-11-13

- `ConnectSandboxRun` no longer takes a request body. `ConnectSandboxRun`, `ConnectSandboxRunWithResponse` and `NewConnectSandboxRunRequest` drop the `ConnectSandboxRunJSONRequestBody` parameter. Existing callers must remove the argument.
- Removed `ConnectSandboxRunWithBody`, `ConnectSandboxRunWithBodyWithResponse`, `NewConnectSandboxRunRequestWithBody`, `ConnectSandboxRunJSONBody` and `ConnectSandboxRunJSONRequestBody`.
- Added sandbox group credential endpoints: `CreateSandboxGroupCredential`, `ListSandboxGroupCredentials`, `RetrieveSandboxGroupCredential`, `UpdateSandboxGroupCredential`, `DeleteSandboxGroupCredential`, `ListSandboxGroupCredentialVersions` and `RestoreSandboxGroupCredential`. The create, update and restore calls also have `WithBody` variants.
- Each new call has a `WithResponse` variant, a `New...Request` builder, a `Parse...Response` function and a response type with a 429 headers type.
- New body types include `CreateSandboxGroupCredentialJSONBody`, `UpdateSandboxGroupCredentialJSONBody` and `RestoreSandboxGroupCredentialJSONBody`. Injection types are `basic`, `cookie`, `header` and `query`, for example `CreateSandboxGroupCredentialJSONBodyInjectionTypeHeader`.
- Added the error response aliases `N400SandboxBuildBadRequest`, `N400SandboxGroupBadRequest`, `N400SandboxSnapshotBadRequest`, `N404SandboxBuildNotFound`, `N409SandboxConnectConflict`, `N409SandboxGroupSuspended` and `N429SandboxCredentialRateLimitOrConflict`.
- The new methods are added to `ClientInterface` and `ClientWithResponsesInterface`, and the `ConnectSandboxRun` signature changes there too. Code that implements these interfaces, such as a mock, must change.

## v0.9.0, 2026-11-12

- `TriggerBuildSourceBuild` now takes a request body. Its signature, and those of `TriggerBuildSourceBuildWithResponse` and `NewTriggerBuildSourceBuildRequest`, gain a `TriggerBuildSourceBuildJSONRequestBody` parameter before the editors. Existing callers must pass a body.
- Added `TriggerBuildSourceBuildWithBody`, `TriggerBuildSourceBuildWithBodyWithResponse` and `NewTriggerBuildSourceBuildRequestWithBody`, plus the types `TriggerBuildSourceBuildJSONBody` and `TriggerBuildSourceBuildJSONRequestBody`. The new field `ClearCache` takes `TriggerBuildSourceBuildJSONBodyClearCacheClear` or `TriggerBuildSourceBuildJSONBodyClearCacheDoNotClear` to clear the build cache before a build.
- Added `DeleteSandboxBuild` and `DeleteSandboxBuildWithResponse`, with `NewDeleteSandboxBuildRequest`, `ParseDeleteSandboxBuildResponse`, `DeleteSandboxBuildResponse` and its 429 headers type.
- `CreateSandboxSnapshotJSONBody.TTLSeconds` sets how long a snapshot lives after its last use. 0 keeps it until deleted. `ExpiresAt` on the same type is deprecated in favor of it.
- Snapshot responses now include `TTLSeconds`, a `*int`. This changes the inline struct types of `CreateSandboxSnapshotResponse.JSON202`, `RetrieveSandboxSnapshotResponse.JSON200` and `SandboxSnapshotWithCursor.Snapshot`, and the return types of `CreateSandboxSnapshotResponse.GetJSON202` and `RetrieveSandboxSnapshotResponse.GetJSON200`. Code that names these struct types must change.
- Doc comment only: snapshot `ExpiresAt` moves forward each time a sandbox is created from the snapshot.
- `DeleteSandboxBuild` and `TriggerBuildSourceBuildWithBody` are added to `ClientInterface`, their `WithResponse` variants to `ClientWithResponsesInterface`, and the `TriggerBuildSourceBuild` signature changes there too. Code that implements these interfaces, such as a mock, must change.
- Raised the Go pin from 1.26.10 to 1.26.11 in `go.mod` and `Dockerfile.dev`. The new toolchain fixes GO-2026-6859 in `net/http`.

## v0.8.0, 2026-11-11

- Sandbox build responses now include `FailureCode`, a `*string` with a machine-checkable reason a build failed. It is null unless the build failed. Treat an unknown code as `internal_error`.
- This changes the inline struct types of `CreateSandboxBuildResponse.JSON201`, `RetrieveSandboxBuildResponse.JSON200` and `SandboxBuildWithCursor.Build`, and the return types of `CreateSandboxBuildResponse.GetJSON201` and `RetrieveSandboxBuildResponse.GetJSON200`. Code that names these struct types must change.
- `ListSandboxSnapshotsParams.Name` filters snapshots by exact name and lists every version of that name, newest first. `NewListSandboxSnapshotsRequest` sends it as the `name` query parameter.
- Doc comment only: `FailureReason` on sandbox builds can include the registry's own error text, so show it as detail next to a message chosen from `FailureCode`.
- Doc comment only: `ConnectSandboxRunJSONBody.Command` is marked deprecated. The API ignores it and the sandbox timeline records the command sent in the run request.

## v0.7.1, 2026-11-10

- Added the run status values `sleeping` and `suspended` to the flow run and task run status enums. `Valid` now accepts both values on each type.
- New flow run constants: `FlowRunWithCursorFlowRunStatusFlowRunStatusSleeping`, `FlowRunWithCursorFlowRunStatusFlowRunStatusSuspended`, `ListFlowRunsParamsStatusFlowRunStatusSleeping`, `ListFlowRunsParamsStatusFlowRunStatusSuspended`, `StartFlowRun202JSONResponseBodyStatusFlowRunStatusSleeping`, `StartFlowRun202JSONResponseBodyStatusFlowRunStatusSuspended`, plus the matching `GetFlowRun200JSONResponseBodyStatus` and `GetFlowRun200JSONResponseBodyAttemptsStatus` constants.
- New task run constants: `TaskRunWithCursorTaskRunStatusSleeping`, `TaskRunWithCursorTaskRunStatusSuspended`, `TaskRunWithCursorTaskRunAttemptsStatusSleeping`, `TaskRunWithCursorTaskRunAttemptsStatusSuspended`, plus the matching `CreateTask202JSONResponseBody` and `GetTaskRun200JSONResponseBody` status and attempts status constants.
- `ListFlowRunsParams.Status` can now filter flow runs by `sleeping` and `suspended`.

## v0.7.0, 2026-11-07

- Added sandbox build support. New client methods: `ListSandboxBuilds`, `CreateSandboxBuild` and `RetrieveSandboxBuild`, each with a `WithResponse` variant. `CreateSandboxBuild` also has `CreateSandboxBuildWithBody` and `CreateSandboxBuildWithBodyWithResponse`.
- Added the matching request builders (`NewListSandboxBuildsRequest`, `NewCreateSandboxBuildRequest`, `NewCreateSandboxBuildRequestWithBody`, `NewRetrieveSandboxBuildRequest`), parsers (`ParseListSandboxBuildsResponse`, `ParseCreateSandboxBuildResponse`, `ParseRetrieveSandboxBuildResponse`) and response types (`ListSandboxBuildsResponse`, `CreateSandboxBuildResponse`, `RetrieveSandboxBuildResponse`), each with a 429 headers type.
- Added the types `SandboxBuildWithCursor`, `ListSandboxBuildsParams`, `CreateSandboxBuildJSONBody` and `CreateSandboxBuildJSONRequestBody`, plus build status enums such as `SandboxBuildWithCursorBuildStatus` and `ListSandboxBuildsParamsStatus` with `Pending`, `Running`, `Succeeded` and `Failed` constants.
- `CreateSandboxJSONBody` has new fields `BuildId`, `BuildName` and `Name`, so a sandbox can start from a succeeded build. `ListSandboxesParams.Name` filters sandboxes by exact name.
- Sandbox responses now include `Name`, a `*string`. This changes the inline struct types of `CreateSandboxResponse.JSON201`, `RetrieveSandboxResponse.JSON200` and `SandboxWithCursor.Sandbox`, and the return types of `CreateSandboxResponse.GetJSON201` and `RetrieveSandboxResponse.GetJSON200`. Code that names these struct types must change.
- Added `JSON409` and `GetJSON409` on `ConnectSandboxRunResponse` and `ConnectSandboxFilesResponse`.
- The four build methods are added to `ClientInterface`, and their `WithResponse` variants to `ClientWithResponsesInterface`. Code that implements these interfaces, such as a mock, must add them.

## v0.6.0, 2026-11-05

- Workflow responses now include `DefaultVersionId`, a `*string` with the ID of the workflow version that new task runs use. It is omitted until a version is registered.
- This changes the inline struct types of `CreateWorkflowResponse.JSON201`, `GetWorkflowResponse.JSON200`, `UpdateWorkflowResponse.JSON200` and `WorkflowWithCursor.Workflow`, and the return types of `CreateWorkflowResponse.GetJSON201`, `GetWorkflowResponse.GetJSON200` and `UpdateWorkflowResponse.GetJSON200`. Code that names these struct types must change.
- Doc comment only: the `CreateSandbox` `TimeoutSeconds` comment now says positive values must be at least 60.

## v0.5.2, 2026-11-04

- Doc comments only. The `CreateSandbox` and `CreateSandboxWithBody` comments, and their `WithResponse` variants on `ClientInterface`, `Client`, `ClientWithResponsesInterface` and `ClientWithResponses`, now say `timeoutSeconds` above 2592000 (30 days) gives a 400 with `code: invalid_timeout_seconds`. They no longer mention the 86400 second (24 hours) limit on Hobby workspaces. No API or behavior change in the client.

## v0.5.1, 2026-11-03

- Added flow support. New client methods: `ListFlows`, `GetFlow`, `StartFlowRun`, `ListFlowRuns`, `GetFlowRun`, `CancelFlowRun`, `ListFlowRunSteps` and `GetFlowRunStep`, each with a `WithResponse` variant. `StartFlowRun` also has `StartFlowRunWithBody` and `StartFlowRunWithBodyWithResponse`.
- Added the matching request builders (`NewListFlowsRequest`, `NewStartFlowRunRequest` and the others), parsers (`ParseListFlowsResponse`, `ParseStartFlowRunResponse` and the others) and response types (`ListFlowsResponse`, `GetFlowRunResponse`, `StartFlowRunResponse` and the others), each with a 429 headers type.
- Added the parameter and body types `ListFlowsParams`, `ListFlowRunsParams`, `ListFlowRunStepsParams`, `GetFlowRunStepParams`, `StartFlowRunJSONBody` and `StartFlowRunJSONRequestBody`.
- Added the models `FlowWithCursor` and `FlowRunWithCursor`, plus enum types and constants for flow run status such as `FlowRunWithCursorFlowRunStatus` and `ListFlowRunsParamsStatus`, flow run step type and status, and flow run error codes.
- Added the `AuditLogEventUpdateServiceBuildSourceEvent` constant.
- The eight flow methods are added to `ClientInterface` and `ClientWithResponsesInterface`. Code that implements these interfaces, such as a mock, must add them.

## v0.5.0, 2026-10-31

- Added sandbox support. New client methods: `ListSandboxes`, `CreateSandbox`, `RetrieveSandbox`, `TerminateSandbox`, `ConnectSandboxRun`, `ConnectSandboxFiles`, `ListSandboxExecutions` and `RetrieveSandboxExecution`, each with `WithResponse` variants and `WithBody` variants where the request has a body.
- Added sandbox group methods: `ListSandboxGroups`, `CreateSandboxGroup`, `RetrieveSandboxGroup` and `UpdateSandboxGroup`.
- Added sandbox snapshot methods: `ListSandboxSnapshots`, `CreateSandboxSnapshot`, `RetrieveSandboxSnapshot` and `DeleteSandboxSnapshot`. All are on `ClientInterface` and `Client`.
- Added the matching request, response, parameter and enum types, for example `ConnectSandboxRunParams`, `ConnectSandboxFilesResponse` and `CreateSandbox201JSONResponseBodyStatus`.
- Added the `AuditLogEventUpdateBuildSourceEvent` constant.
- Blueprint responses now include `OwnerId`. This changes the inline struct types of `BlueprintWithCursor.Blueprint`, `RetrieveBlueprintResponse.JSON200` and `UpdateBlueprintResponse.JSON200`, and the return types of `RetrieveBlueprintResponse.GetJSON200` and `UpdateBlueprintResponse.GetJSON200`. Code that names these struct types must change.
- `scripts/patch-spec.sh` now drops `x-go-type: SandboxPlan` from the spec. No component declares that type, so the generated package did not compile. The sandbox plan fields are generated as union types such as `CreateSandbox201JSONResponseBody_Plan`.

## v0.4.5, 2026-10-30

- Doc comments only. `BackgroundWorkerDetailsPOST.BuildSourceId`, `CronJobDetailsPOST.BuildSourceId`, `PrivateServiceDetailsPOST.BuildSourceId`, `WebServiceDetailsPOST.BuildSourceId` and `ServicePATCH.BuildSourceId` now say a git-backed Build Source must be in the same region as the service. Otherwise the API rejects the request with 400 and `code: build_source_region_mismatch`.
- `Service.BuildSourceId` has a doc comment with the same region requirement.
- The `CreateService` and `UpdateService` client methods (`CreateServiceWithBody`, `CreateServiceWithBodyWithResponse`, `UpdateServiceWithBody`, `UpdateServiceWithBodyWithResponse` and their JSON variants) document the 400 `build_source_region_mismatch` error. No API or behavior change in the client.

## v0.4.4, 2026-10-29

- Added the `AuditLogEventLinkBuildSourceEnvGroupEvent` constant (`"LinkBuildSourceEnvGroupEvent"`) and the `AuditLogEventUnlinkBuildSourceEnvGroupEvent` constant (`"UnlinkBuildSourceEnvGroupEvent"`). `AuditLogEvent.Valid` now accepts both values.

## v0.4.3, 2026-10-28

- Added the `AuditLogEventDeleteBuildSourceEvent` constant (`"DeleteBuildSourceEvent"`). `AuditLogEvent.Valid` now accepts the new value.

## v0.4.2, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.4.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.4.0, 2026-10-27

- Removed the `AuditLogEventCreateArtifactSourceEvent` constant and added `AuditLogEventCreateBuildSourceEvent` (`"CreateBuildSourceEvent"`). `AuditLogEvent.Valid` accepts the new value and rejects `"CreateArtifactSourceEvent"`. Code that names the old constant must change.
- Removed `ServicePATCH.BuildId`. Code that sets it must change. Use `ServicePATCH.BuildSourceId` to link a service to a Build Source.
- Added `Deploy.BuildId`, a `*string` with the ID of the build a deploy shipped. It is only set for deploys of a build from a Build Source.

## v0.3.0, 2026-10-23

- Added the `DiskSnapshotRestored` event type: `EventTypeParamDiskSnapshotRestored`, `ListEventsParamsTypeDiskSnapshotRestored`, `CreateWebhookJSONBodyEventFilterDiskSnapshotRestored` and `CreateWebhook201JSONResponseBodyEventFilterDiskSnapshotRestored`.
- Added a new event details variant with `FromServiceEventWithCursorEventDetails46`, `MergeServiceEventWithCursorEventDetails46` and the matching `FromRetrieveEvent200JSONResponseBodyDetails046`, `MergeRetrieveEvent200JSONResponseBodyDetails046` and `AsRetrieveEvent200JSONResponseBodyDetails046`.
- The new variant is inserted in the middle of the numbered event details types, so the generator renumbers the types after it. `ServiceEventWithCursorEventDetails22` to `46` and `RetrieveEvent200JSONResponseBodyDetails022` to `046` now name different shapes than in v0.2.0. For example `...Details22Status` is now `...Details23Status`, and `...Details29PreDeployStatus` is now `...Details30PreDeployStatus`. Code that names these types or calls their `From` and `As` methods must change.
- Some numbered types switched between a struct and `map[string]interface{}`, for example `ServiceEventWithCursorEventDetails25` and `26`. The `Trigger` field of `...Details27` and `...Details41` changed type, and `...Details41.Trigger` is now a `string`.
- Added fields `InstanceId`, `SnapshotCreatedAt` and `TriggeredByUser` on the disk snapshot event details type, and `DiskId` on the disk event details type.

## v0.2.0, 2026-10-22

- Added `UpdateBlueprintJSONBody.Branch` (and so `UpdateBlueprintJSONRequestBody.Branch`), a `*string` for the Git branch to read the Blueprint file from. It needs Blueprint onboarding early access, and updating it does not plan a sync.
- Added `UpdateBlueprintResponse.JSON400` and `UpdateBlueprintResponse.GetJSON400`. `ParseUpdateBlueprintResponse` now decodes a 400 JSON response into `Error`.
- Changed `UpdateBlueprintResponse.JSON404` and `GetJSON404` from `*N404NotFound` to `*Error`. `ParseUpdateBlueprintResponse` decodes a 404 response into `Error`. Code that uses the old type must change.

## v0.1.6, 2026-10-21

- `ServicePATCH.BuildSourceId` doc comment now says the field cannot be combined with other `serviceDetails` fields except `startCommand`. It also says a native runtime needs a start command and a Docker or image runtime rejects one. No API or behavior change in the client.
- The module now requires Go 1.26.10 in `go.mod` (was 1.26.9), which includes the fix for GO-2026-6809 in `crypto/x509` reported by govulncheck. The development image and the setup reference in the agent skill use the same version.

## v0.1.5, 2026-10-20

- `CreateTaskJSONBody.IdempotencyKey` doc comment now says idempotency keys are scoped to a workflow, not to a single workflow version. No API or behavior change in the client.

## v0.1.4, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.
- The README example matches `example_test.go` again.

## v0.1.3, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.2, 2026-10-17

- Regenerated `render` from Render's OpenAPI document, spec version 1.0.0.
- `ListBlueprintSyncs` and `ListBlueprintSyncsWithResponse` doc comments now say that syncs in the `created` state, planned but not approved, are not included in the returned list.

## v0.1.1, 2026-10-16

- Added the `go-render-api` agent skill. It installs with `claude plugin install go-render-api@psyb0t` in Claude Code, `codex plugin add go-render-api@psyb0t` in Codex and `openclaw skills install @psyb0t/go-render-api` from ClawHub.

## v0.1.0, 2026-10-16

- Added `render`, a REST client generated with oapi-codegen from Render's public OpenAPI document (OpenAPI 3.0.2, spec version 1.0.0, 140 paths).
- `make generate` downloads the current spec from api-docs.render.com, patches the references and single-branch unions oapi-codegen can't handle, and regenerates the client. The spec is not committed.
