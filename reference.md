# Reference
## Deployment
<details><summary><code>client.Deployment.LicenseStatus() -> *cloudpdf.DeploymentLicenseStatusResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Deployment.LicenseStatus(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Deployment.Modules() -> *cloudpdf.DeploymentModulesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What each module declares, for a dashboard or a script that lists modules, offers their permissions in its dialogs and shows their meters. Which tenants may use one is in their `features` (`tenants.get`); what it costs, if anything, is the operator's.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Deployment.Modules(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc
<details><summary><code>client.Doc.Head(DocID) -> *cloudpdf.DocHeadResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.HeadDocRequest{
    DocID: "docId",
}
client.Doc.Head(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Changes(DocID, LayerName, request) -> *cloudpdf.DocChangesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Each change stands on its own and names itself by `opId`: a refused change rolls back alone, and the answer lists every change in order, applied with its result or refused with its error. Asked again under its `opId`, a change gets the same answer, refusals included; a different change under an answered `opId` is refused (IdempotencyKeyReused). `{ opId, undoOf }` undoes an earlier change of the caller, here or in an earlier request; an undo leaves alone what was changed since, and the undo of an undo redoes. A redaction, a flatten, a form repair or a completed signature ends undo for the changes before it (UndoUnavailable). Each op is checked against its own capability: annotation ops need `doc.annotate.modify`, form values `doc.forms.fill`, form structure `doc.forms.modify`, metadata `doc.metadata.modify`, outline `doc.outline.modify`, pages `doc.pages.assemble`, embedded files `doc.attachments.modify`. Bytes (a stamp's drawing, an attached file, a signature's artwork, a PDF whose pages come in) travel as multipart: a JSON `body` part, each op naming its files by role as `resources: { <role>: '<key>' }`, and each file as the part `resource:<key>`. At most 64 changes per request and 512 ops per change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DocChangesRequest{
    DocID: "docId",
    LayerName: "layerName",
    Changes: []*cloudpdf.DocChangesRequestChangesItem{
        &cloudpdf.DocChangesRequestChangesItem{
            OpID: "opId",
        },
    },
}
client.Doc.Changes(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**changes:** `[]*cloudpdf.DocChangesRequestChangesItem` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Download(DocID, LayerName) -> string</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DownloadDocRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Download(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.DownloadLink(DocID, LayerName, request) -> *cloudpdf.DocDownloadLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The link opens the layer as it is when created: once the layer changes, it answers 404, so create it right before handing it over. It downloads that one file and nothing else, and a password-protected document is checked when the link is created. Deployments that verify tokens with their own keys (JWKS) mint links on their backend: a doc token with `layer_name`, a `download: { docVersion, mode: "incremental" }` claim and a short `exp`, passed as `link` on the versioned download URL.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DocDownloadLinkRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.DownloadLink(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**expiresInSeconds:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Manifest(DocID, LayerName) -> *cloudpdf.DocManifestResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.ManifestDocRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Manifest(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Render(DocID, LayerName, PageKey) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Render parameters (viewport, format) pass as flat dotted query keys, e.g. `?viewport.kind=width&viewport.width=800`; the full grammar is documented with the viewer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.RenderDocRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
}
client.Doc.Render(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Text(DocID, LayerName, PageKey) -> *cloudpdf.DocTextResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.TextDocRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
}
client.Doc.Text(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Grants
<details><summary><code>client.Grants.Exchange(request) -> *cloudpdf.GrantsExchangeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Unauthenticated, but requires a browser Origin header, checked against the grant allowlist. Unknown, deleted, paused and archived grants are indistinguishable (404). Passphrase-protected grants return 422 GrantPassphraseRequired until `passphrase` is supplied. A grant that asks its visitors who they are on open returns 422 VisitorIdentityRequired until the required answers are given; `error.details` carries `fields` (what the grant asks), `missing`, `invalid`, `purpose` and `privacyUrl`. A grant that asks before the first change issues the session at once with `visitor.identityRequest`, and writes answer 403 VisitorIdentityRequired with the same details until the visitor exchanges again with their answers. Answers that can not be taken answer 422 on any grant. Mounted only when the deployment can sign (HS256 mode).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.GrantsExchangeRequest{
    Grant: "grant",
}
client.Grants.Exchange(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**grant:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**passphrase:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**visitorHandle:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**restart:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**visitorIdentity:** `*cloudpdf.GrantsExchangeRequestVisitorIdentity` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Grants.List(TenantID) -> *cloudpdf.GrantsListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.ListGrantsRequest{
    TenantID: "tenantId",
}
client.Grants.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**docID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**archived:** `*bool` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Grants.Create(TenantID, request) -> *cloudpdf.GrantsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The returned id is what a link page or an embed opens. Its scope gives only document permissions the caller holds itself, as tokens.issue does. Mounted only when the deployment can sign (HS256 mode) — exchange mints session JWTs, so grants exist only where minting does.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.GrantsCreateRequest{
    TenantID: "tenantId",
    DocID: "docId",
    Scope: []string{
        "scope",
    },
}
client.Grants.Create(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**layerMode:** `*cloudpdf.GrantsCreateRequestLayerMode` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**keepVisitorLayers:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**visitorIdleSeconds:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**visitorIdentity:** `*cloudpdf.GrantsCreateRequestVisitorIdentity` 
    
</dd>
</dl>

<dl>
<dd>

**identity:** `*cloudpdf.Identity` 
    
</dd>
</dl>

<dl>
<dd>

**scope:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**origins:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**passphrase:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**sessionTTLSeconds:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**expiresAt:** `*time.Time` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Grants.Get(TenantID, GrantID) -> *cloudpdf.GrantsGetResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.GetGrantsRequest{
    TenantID: "tenantId",
    GrantID: "grantId",
}
client.Grants.Get(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**grantID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Grants.Delete(TenantID, GrantID) -> error</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DeleteGrantsRequest{
    TenantID: "tenantId",
    GrantID: "grantId",
}
client.Grants.Delete(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**grantID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Grants.Update(TenantID, GrantID, request) -> *cloudpdf.GrantsUpdateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.GrantsUpdateRequest{
    TenantID: "tenantId",
    GrantID: "grantId",
}
client.Grants.Update(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**grantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**layerMode:** `*cloudpdf.GrantsUpdateRequestLayerMode` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**keepVisitorLayers:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**visitorIdleSeconds:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**visitorIdentity:** `*cloudpdf.GrantsUpdateRequestVisitorIdentity` 
    
</dd>
</dl>

<dl>
<dd>

**identity:** `*cloudpdf.Identity` 
    
</dd>
</dl>

<dl>
<dd>

**scope:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**origins:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**passphrase:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**sessionTTLSeconds:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**disabled:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**expiresAt:** `*time.Time` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Grants.Archive(TenantID, GrantID) -> *cloudpdf.GrantsArchiveResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Archiving is final: an archived grant never exchanges again, and to give access again you create a new grant. Pausing (`disabled`) is the reversible stop. An archived grant no longer counts as using its shared layer, so that layer can be deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.ArchiveGrantsRequest{
    TenantID: "tenantId",
    GrantID: "grantId",
}
client.Grants.Archive(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**grantID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Tenants
<details><summary><code>client.Tenants.List() -> *cloudpdf.TenantsListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.ListTenantsRequest{}
client.Tenants.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Tenants.Create(request) -> *cloudpdf.TenantsCreateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.TenantsCreateRequest{
    ID: "id",
}
client.Tenants.Create(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Tenants.Get(TenantID) -> *cloudpdf.TenantsGetResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.GetTenantsRequest{
    TenantID: "tenantId",
}
client.Tenants.Get(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Tenants.Delete(TenantID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Destroys the tenant and everything in its namespace — documents, layers, stored bytes, audit history. Irreversible.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DeleteTenantsRequest{
    TenantID: "tenantId",
}
client.Tenants.Delete(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Tenants.Update(TenantID, request) -> *cloudpdf.TenantsUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A feature names an installed module; any other id is a 400. A module route answers a tenant without its feature 403 FeatureNotEnabled, and one whose feature is stopped 402 FeatureStopped (details.feature, details.stopped). Other replicas apply a change within 30 seconds.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.TenantsUpdateRequest{
    TenantID: "tenantId",
    Features: []*cloudpdf.TenantFeature{
        &cloudpdf.TenantFeature{
            ID: "id",
        },
    },
}
client.Tenants.Update(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**features:** `[]*cloudpdf.TenantFeature` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Tenants.Resume(TenantID) -> error</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.ResumeTenantsRequest{
    TenantID: "tenantId",
}
client.Tenants.Resume(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Tenants.Suspend(TenantID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Instantly reversible with resume. The API token is exempt, so a suspended tenant can still be inspected, exported, resumed, or deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.TenantsSuspendRequest{
    TenantID: "tenantId",
}
client.Tenants.Suspend(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**reason:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Tenants.Usage(TenantID) -> *cloudpdf.TenantsUsageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Facts only — no limits or billing state. Views count grant exchanges plus authorized /v1/access requests, deduplicated across the two.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.UsageTenantsRequest{
    TenantID: "tenantId",
}
client.Tenants.Usage(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**period:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**from:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**to:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Documents
<details><summary><code>client.Documents.List(TenantID) -> *cloudpdf.DocumentsListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.ListDocumentsRequest{
    TenantID: "tenantId",
}
client.Documents.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**state:** `*cloudpdf.ListDocumentsRequestState` — Only documents in this state. Without it, every state except deleting.
    
</dd>
</dl>

<dl>
<dd>

**q:** `*string` — Only documents whose name contains this text, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**folderID:** `*string` — Only documents directly in this folder (root: the top level). Without it, documents in every folder.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `*cloudpdf.ListDocumentsRequestSort` — createdAt (default), name (ignoring case), or size (stored bytes; 0 while pending).
    
</dd>
</dl>

<dl>
<dd>

**order:** `*cloudpdf.ListDocumentsRequestOrder` — Defaults to the reading order of the sort: A to Z for name, newest and largest first otherwise.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Documents.Get(TenantID, DocID) -> *cloudpdf.DocumentsGetResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.GetDocumentsRequest{
    TenantID: "tenantId",
    DocID: "docId",
}
client.Documents.Get(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Documents.Delete(TenantID, DocID) -> error</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DeleteDocumentsRequest{
    TenantID: "tenantId",
    DocID: "docId",
}
client.Documents.Delete(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Documents.Update(TenantID, DocID, request) -> *cloudpdf.DocumentsUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A document that is being deleted answers 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DocumentsUpdateRequest{
    TenantID: "tenantId",
    DocID: "docId",
    Name: "name",
}
client.Documents.Update(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — What people call the document: shown in dashboards, searched and sorted by. 1 to 255 characters, no control characters, no leading or trailing whitespace. Names need not be unique.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Documents.Commit(TenantID, DocID, request) -> *cloudpdf.DocumentsCommitResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

An upload token commits only the documents it started; any other document answers 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DocumentsCommitRequest{
    TenantID: "tenantId",
    DocID: "docId",
    Sha256: "sha256",
}
client.Documents.Commit(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**sha256:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Documents.Download(TenantID, DocID) -> string</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DownloadDocumentsRequest{
    TenantID: "tenantId",
    DocID: "docId",
}
client.Documents.Download(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Documents.Thumbnail(TenantID, DocID) -> string</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.ThumbnailDocumentsRequest{
    TenantID: "tenantId",
    DocID: "docId",
}
client.Documents.Thumbnail(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Documents.UploadProxy(TenantID, DocID, request) -> *cloudpdf.DocumentsUploadProxyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This bounded origin-mediated fallback must only be used after documents.init returns upload.kind=proxy. Auto mode prefers a presigned object-store PUT whenever available. An upload token sends files only to the documents it started.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.UploadProxyDocumentsRequest{
    TenantID: "tenantId",
    DocID: "docId",
    File: strings.NewReader(
        "",
    ),
}
client.Documents.UploadProxy(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Documents.ImportFrom(TenantID, request) -> *cloudpdf.DocumentsImportFrom200Response</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Default mode is synchronous and bounded: the response returns only after the transfer verified and committed (or failed). mode=async (connection sources only) answers 202 immediately and an in-process worker performs the transfer with leased, fenced retries; poll the document until ready/failed. The deployment import policy gates scheme, network range, and size; sources must declare a length. CloudPDF copies and owns the bytes — the source is never referenced in place. A 502 marks a retryable upstream failure: retry with the same idempotencyKey to resume the same document. URL sources are capabilities and never echoed back. Connection sources name operator-registered storage (bucket/prefix scope, allowed credential classes, and tenant bindings are deployment configuration); `revision` is provider-interpreted (S3 VersionId, GCS generation, Azure version id).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DocumentsImportFromRequest{
    TenantID: "tenantId",
    Source: &cloudpdf.DocumentsImportFromRequestSource{
        URL: &cloudpdf.DocumentsImportFromRequestSourceURL{
            URL: "url",
        },
    },
}
client.Documents.ImportFrom(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**source:** `*cloudpdf.DocumentsImportFromRequestSource` — Where CloudPDF pulls the bytes from. The two shapes differ in who supplies the authority to read, not in which storage vendor holds the file.
    
</dd>
</dl>

<dl>
<dd>

**expected:** `*cloudpdf.DocumentsImportFromRequestExpected` — Integrity pins, enforced when present. When absent, the server-observed values become authoritative.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — What people call the document: shown in dashboards, searched and sorted by. 1 to 255 characters, no control characters, no leading or trailing whitespace. Names need not be unique.
    
</dd>
</dl>

<dl>
<dd>

**folderID:** `*string` — A folder id, or root for the top level.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `map[string]any` 
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Retrying with the same key resumes the same document rather than importing a second copy — including after a 502.
    
</dd>
</dl>

<dl>
<dd>

**dedupMode:** `*cloudpdf.DocumentsImportFromRequestDedupMode` — always-create (default) creates a new document every time. reuse-existing returns a document that already holds the same content instead of storing it twice.
    
</dd>
</dl>

<dl>
<dd>

**docID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**mode:** `*cloudpdf.DocumentsImportFromRequestMode` — sync (default) holds the response open for the whole transfer. async answers 202 with the document pending and transfers in the background; it requires a connection source, and filesystem connections additionally require expected.sha256.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Documents.Init(TenantID, request) -> *cloudpdf.DocumentsInitResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

With an upload token, the document goes into the token's folder with the token's metadata, whatever the request says; sizeBytes must be within the token's maxBytes, and the token makes at most maxFiles documents (403 after). docId, idempotencyKey and dedupMode reuse-existing are refused (400): each could reach a document the token didn't make.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DocumentsInitRequest{
    TenantID: "tenantId",
    SizeBytes: 1,
    ContentSha256: "contentSha256",
}
client.Documents.Init(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**sizeBytes:** `int` 
    
</dd>
</dl>

<dl>
<dd>

**contentSha256:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — What people call the document: shown in dashboards, searched and sorted by. 1 to 255 characters, no control characters, no leading or trailing whitespace. Names need not be unique.
    
</dd>
</dl>

<dl>
<dd>

**folderID:** `*string` — A folder id, or root for the top level.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `map[string]any` 
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**dedupMode:** `*cloudpdf.DocumentsInitRequestDedupMode` — always-create (default) creates a new document every time. reuse-existing returns a document that already holds the same content instead of storing it twice.
    
</dd>
</dl>

<dl>
<dd>

**docID:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**uploadTTLSeconds:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**uploadPreference:** `*cloudpdf.DocumentsInitRequestUploadPreference` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Folders
<details><summary><code>client.Folders.List(TenantID) -> *cloudpdf.FoldersListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.ListFoldersRequest{
    TenantID: "tenantId",
}
client.Folders.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**parentID:** `*string` — Only the folders directly in this folder (root: the top level). Without it, every folder.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Folders.Create(TenantID, request) -> *cloudpdf.FoldersCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

409 Conflict carries `details.reason`: `name-taken` (a sibling has the name, ignoring case; `details.name`) or `too-deep` (folders nest at most 100 levels; `details.maxDepth`). 404 when the parent folder does not exist.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.FoldersCreateRequest{
    TenantID: "tenantId",
    Name: "name",
}
client.Folders.Create(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — What people call the folder: 1 to 255 characters, no control characters, no leading or trailing whitespace, and unique among the folder's siblings, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**parentID:** `*string` — A folder id, or root for the top level.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Folders.Get(TenantID, FolderID) -> *cloudpdf.FoldersGetResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.GetFoldersRequest{
    TenantID: "tenantId",
    FolderID: "folderId",
}
client.Folders.Get(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**folderID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Folders.Delete(TenantID, FolderID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Without recursive, a folder with anything inside is refused: 409 Conflict with `details.reason` `not-empty` and what it holds, counted over every level below, in `details.folders` and `details.documents`. With recursive=true, the folder and every folder under it go at once, and every document in them stops opening, leaves every list and stops answering its grants at once; their stored files and grants are removed in the background. Uploads into those folders that have not committed cannot commit.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.DeleteFoldersRequest{
    TenantID: "tenantId",
    FolderID: "folderId",
}
client.Folders.Delete(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**folderID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**recursive:** `*bool` — true deletes everything in the folder too. Never the default.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Folders.Update(TenantID, FolderID, request) -> *cloudpdf.FoldersUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

409 Conflict with `details.reason` `name-taken` when a sibling has the name, ignoring case.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.FoldersUpdateRequest{
    TenantID: "tenantId",
    FolderID: "folderId",
    Name: "name",
}
client.Folders.Update(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**folderID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — What people call the folder: 1 to 255 characters, no control characters, no leading or trailing whitespace, and unique among the folder's siblings, ignoring case.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Folders.MoveInto(TenantID, FolderID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Up to 1,000 ids in total. A folder moves with everything in it. 404 NotFound names the ids that do not exist or are being deleted in `details.docIds` and `details.folderIds`. 409 Conflict carries `details.reason`: `cycle` (the destination is a moved folder or inside one; `details.folderId`), `too-deep` (the move would nest folders deeper than 100 levels; `details.maxDepth`) or `name-taken` (a moved folder's name is taken in the destination, ignoring case; `details.name`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.FoldersMoveIntoRequest{
    TenantID: "tenantId",
    FolderID: "folderId",
}
client.Folders.MoveInto(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**folderID:** `string` — A folder id, or root for the top level.
    
</dd>
</dl>

<dl>
<dd>

**docIDs:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**folderIDs:** `[]string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Tokens
<details><summary><code>client.Tokens.Issue(TenantID, request) -> *cloudpdf.TokensIssueResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Authority mints only downward: kind "doc" gives only document permissions the caller holds itself, kind "tenant" requires the API token, and kind "upload" requires docs.create instead of tokens.issue-doc, since an upload token can do only what docs.create allows. Mounted only when the deployment can sign (HS256 mode); asymmetric deployments mint with their own private key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.IssueTokensRequest{
    TenantID: "tenantId",
    Body: &cloudpdf.TokensIssueRequest{
        Doc: &cloudpdf.TokensIssueRequestDoc{
            Sub: "sub",
            DocID: "docId",
            Scope: []string{
                "scope",
            },
            ExpiresInSeconds: 1,
        },
    },
}
client.Tokens.Issue(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `*cloudpdf.TokensIssueRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Tokens.Revoke(TenantID, Jti, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Mounted only when the deployment enables token revocation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &cloudpdf.TokensRevokeRequest{
    TenantID: "tenantId",
    Jti: "jti",
}
client.Tokens.Revoke(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**jti:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**reason:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**expiresAt:** `*time.Time` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Annotations
<details><summary><code>client.Doc.Annotations.ListAll(DocID, LayerName) -> cloudpdf.DocAnnotationsListAllResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one entry per page plus the audit-log cursor for reconciling subsequent document events. Page order is unspecified; join by `page` (a `PageRef`) when display order matters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ListAllAnnotationsRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Annotations.ListAll(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Annotations.List(DocID, LayerName, PageKey) -> cloudpdf.DocAnnotationsListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ListAnnotationsRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
}
client.Doc.Annotations.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Annotations.Create(DocID, LayerName, PageKey, request) -> *cloudpdf.DocAnnotationsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Doc JWTs may instead carry collab scopes (annotations:create:self, …) that refine per-annotation authorship rules; the API token is exempt from both.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.CreateAnnotationsRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
    Body: map[string]any{
        "key": "value",
    },
}
client.Doc.Annotations.Create(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**request:** `cloudpdf.DocAnnotationsCreateRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Annotations.Delete(DocID, LayerName, PageKey, AnnotationKey) -> *cloudpdf.DocAnnotationsDeleteResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DeleteAnnotationsRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
    AnnotationKey: "annotationKey",
}
client.Doc.Annotations.Delete(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**annotationKey:** `string` — The annotation's address on the page: `obj:N`, its indirect object number, or `base:N` for an annotation the uploaded file stored inline (without an object number of its own), the position it was born at in the page's /Annots. The name the annotation's `ref` carries for life.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Annotations.Update(DocID, LayerName, PageKey, AnnotationKey, request) -> *cloudpdf.DocAnnotationsUpdateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.UpdateAnnotationsRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
    AnnotationKey: "annotationKey",
    Body: map[string]any{
        "key": "value",
    },
}
client.Doc.Annotations.Update(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**annotationKey:** `string` — The annotation's address on the page: `obj:N`, its indirect object number, or `base:N` for an annotation the uploaded file stored inline (without an object number of its own), the position it was born at in the page's /Annots. The name the annotation's `ref` carries for life.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**request:** `cloudpdf.DocAnnotationsUpdateRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Annotations.ReadAppearance(DocID, LayerName, PageKey, AnnotationKey) -> string</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ReadAppearanceAnnotationsRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
    AnnotationKey: "annotationKey",
}
client.Doc.Annotations.ReadAppearance(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**annotationKey:** `string` — The annotation's address on the page: `obj:N`, its indirect object number, or `base:N` for an annotation the uploaded file stored inline (without an object number of its own), the position it was born at in the page's /Annots. The name the annotation's `ref` carries for life.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Annotations.ReadFile(DocID, LayerName, PageKey, AnnotationKey) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A file that decodes past the server's limit is refused (PayloadTooLarge).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ReadFileAnnotationsRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
    AnnotationKey: "annotationKey",
}
client.Doc.Annotations.ReadFile(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**annotationKey:** `string` — The annotation's address on the page: `obj:N`, its indirect object number, or `base:N` for an annotation the uploaded file stored inline (without an object number of its own), the position it was born at in the page's /Annots. The name the annotation's `ref` carries for life.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Annotations.ExportAppearance(DocID, LayerName, PageKey, request) -> string</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ExportAppearanceAnnotationsRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
    Body: map[string]any{
        "string": map[string]any{
            "key": "value",
        },
    },
}
client.Doc.Annotations.ExportAppearance(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**request:** `cloudpdf.DocAnnotationsExportAppearanceRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Annotations.Flatten(DocID, LayerName, PageKey, request) -> *cloudpdf.DocAnnotationsFlattenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.FlattenAnnotationsRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
    Body: map[string]any{
        "key": "value",
    },
}
client.Doc.Annotations.Flatten(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**request:** `cloudpdf.DocAnnotationsFlattenRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Annotations.Reorder(DocID, LayerName, PageKey, request) -> *cloudpdf.DocAnnotationsReorderResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DocAnnotationsReorderRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
    Refs: []*cloudpdf.AnnotationRef{
        &cloudpdf.AnnotationRef{
            ObjectNumber: &cloudpdf.AnnotationRefObjectNumber{
                Page: &cloudpdf.PageRef{
                    Kind: cloudpdf.PageRefKindObjectNumber,
                    ObjectNumber: 1,
                },
                ObjectNumber: 1,
            },
        },
    },
    Position: &cloudpdf.AnnotationPosition{
        AnnotationPositionZero: cloudpdf.AnnotationPositionZeroStart,
    },
}
client.Doc.Annotations.Reorder(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**refs:** `[]*cloudpdf.AnnotationRef` 
    
</dd>
</dl>

<dl>
<dd>

**position:** `*cloudpdf.AnnotationPosition` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Attachments
<details><summary><code>client.Doc.Attachments.Download(DocID, LayerName, FileKey) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A file that decodes past the server's limit is refused (PayloadTooLarge).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DownloadAttachmentsRequest{
    DocID: "docId",
    LayerName: "layerName",
    FileKey: "fileKey",
}
client.Doc.Attachments.Download(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**fileKey:** `string` — The embedded file's name-tree key (its `ref.key`), token-text encoded, as `fieldKey` is.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Attachments.List(DocID, LayerName) -> cloudpdf.DocAttachmentsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A file-attachment annotation's file is listed with the annotation; read its bytes with `doc.annotations.readFile`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ListAttachmentsRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Attachments.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Fonts
<details><summary><code>client.Doc.Fonts.List(DocID, LayerName) -> cloudpdf.DocFontsListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ListFontsRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Fonts.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Fonts.Resolve(DocID, LayerName, request) -> cloudpdf.DocFontsResolveResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ResolveFontsRequest{
    DocID: "docId",
    LayerName: "layerName",
    Body: &cloudpdf.FontResolveRequest{
        Runs: []*cloudpdf.FontResolveRun{
            &cloudpdf.FontResolveRun{
                Text: "text",
            },
        },
    },
}
client.Doc.Fonts.Resolve(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**request:** `cloudpdf.DocFontsResolveRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Forms
<details><summary><code>client.Doc.Forms.List(DocID, LayerName) -> *cloudpdf.DocFormsListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ListFormsRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Forms.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Forms.ReorderCalculations(DocID, LayerName, request) -> *cloudpdf.DocFormsReorderCalculationsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DocFormsReorderCalculationsRequest{
    DocID: "docId",
    LayerName: "layerName",
    Fields: []*cloudpdf.FormFieldRef{
        &cloudpdf.FormFieldRef{
            ObjectNumber: &cloudpdf.FormFieldRefObjectNumber{
                ObjectNumber: 1,
            },
        },
    },
    Position: &cloudpdf.FieldPosition{
        FieldPositionZero: cloudpdf.FieldPositionZeroStart,
    },
}
client.Doc.Forms.ReorderCalculations(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**fields:** `[]*cloudpdf.FormFieldRef` 
    
</dd>
</dl>

<dl>
<dd>

**position:** `*cloudpdf.FieldPosition` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Forms.SetValue(DocID, LayerName, FieldKey, request) -> *cloudpdf.DocFormsSetValueResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.SetValueFormsRequest{
    DocID: "docId",
    LayerName: "layerName",
    FieldKey: "fieldKey",
    Body: map[string]any{
        "key": "value",
    },
}
client.Doc.Forms.SetValue(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**request:** `cloudpdf.DocFormsSetValueRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Forms.Reset(DocID, LayerName, request) -> *cloudpdf.DocFormsResetResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DocFormsResetRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Forms.Reset(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**refs:** `[]*cloudpdf.FormFieldRef` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Forms.DeleteWidget(DocID, LayerName, PageKey, AnnotationKey) -> *cloudpdf.DocFormsDeleteWidgetResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DeleteWidgetFormsRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
    AnnotationKey: "annotationKey",
}
client.Doc.Forms.DeleteWidget(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**annotationKey:** `string` — The annotation's address on the page: `obj:N`, its indirect object number, or `base:N` for an annotation the uploaded file stored inline (without an object number of its own), the position it was born at in the page's /Annots. The name the annotation's `ref` carries for life.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Forms.UpdateWidget(DocID, LayerName, PageKey, AnnotationKey, request) -> *cloudpdf.DocFormsUpdateWidgetResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DocFormsUpdateWidgetRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
    AnnotationKey: "annotationKey",
    Patch: &cloudpdf.WidgetPatch{},
}
client.Doc.Forms.UpdateWidget(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**annotationKey:** `string` — The annotation's address on the page: `obj:N`, its indirect object number, or `base:N` for an annotation the uploaded file stored inline (without an object number of its own), the position it was born at in the page's /Annots. The name the annotation's `ref` carries for life.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**patch:** `*cloudpdf.WidgetPatch` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Forms.ReorderWidgets(DocID, LayerName, PageKey, request) -> *cloudpdf.DocFormsReorderWidgetsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DocFormsReorderWidgetsRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
    Widgets: []*cloudpdf.AnnotationRef{
        &cloudpdf.AnnotationRef{
            ObjectNumber: &cloudpdf.AnnotationRefObjectNumber{
                Page: &cloudpdf.PageRef{
                    Kind: cloudpdf.PageRefKindObjectNumber,
                    ObjectNumber: 1,
                },
                ObjectNumber: 1,
            },
        },
    },
    Position: &cloudpdf.AnnotationPosition{
        AnnotationPositionZero: cloudpdf.AnnotationPositionZeroStart,
    },
}
client.Doc.Forms.ReorderWidgets(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**widgets:** `[]*cloudpdf.AnnotationRef` 
    
</dd>
</dl>

<dl>
<dd>

**position:** `*cloudpdf.AnnotationPosition` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Metadata
<details><summary><code>client.Doc.Metadata.Get(DocID, LayerName) -> cloudpdf.DocMetadataGetResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.GetMetadataRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Metadata.Get(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Outline
<details><summary><code>client.Doc.Outline.Get(DocID, LayerName) -> cloudpdf.DocOutlineGetResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.GetOutlineRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Outline.Get(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Pages
<details><summary><code>client.Doc.Pages.SetScale(DocID, LayerName, PageKey, request) -> *cloudpdf.DocPagesSetScaleResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DocPagesSetScaleRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
}
client.Doc.Pages.SetScale(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**measure:** `*doc.DocPagesSetScaleRequestMeasure` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Pages.Viewports(DocID, LayerName, PageKey) -> *cloudpdf.DocPagesViewportsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ViewportsPagesRequest{
    DocID: "docId",
    LayerName: "layerName",
    PageKey: "pageKey",
}
client.Doc.Pages.Viewports(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**pageKey:** `string` — The page's address, `obj:N`: the page's indirect object number, the durable identity every `PageLayout.ref` carries. Mirrors `annotationKey` and `fieldKey`.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Pages.Extract(DocID, LayerName, request) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A read, not a mutation: the source document is untouched and no event is published. Body is `{"pages": PageRef[], "flatten"?: {"usage"?: "display" | "print"}, "includeAnnotations"?: boolean, "includeFormFields"?: boolean}`; the response body is the new PDF. With `flatten` the copy is the pages as they draw for `usage` (`"print"`: a print copy): the annotations and form fields painted in, nothing interactive left, layers in their state for the usage. A flattened copy takes `doc.download` or `doc.download.flattened`, and paints only what the caller may read; `includeAnnotations` and `includeFormFields` choose what it paints, and are refused without `flatten`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ExtractPagesRequest{
    DocID: "docId",
    LayerName: "layerName",
    Body: map[string]any{
        "string": map[string]any{
            "key": "value",
        },
    },
}
client.Doc.Pages.Extract(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**request:** `cloudpdf.DocPagesExtractRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Pages.Flatten(DocID, LayerName, request) -> *cloudpdf.DocPagesFlattenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.FlattenPagesRequest{
    DocID: "docId",
    LayerName: "layerName",
    Body: map[string]any{
        "key": "value",
    },
}
client.Doc.Pages.Flatten(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**request:** `cloudpdf.DocPagesFlattenRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Pages.SetName(DocID, LayerName, request) -> *cloudpdf.DocPagesSetNameResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.SetNamePagesRequest{
    DocID: "docId",
    LayerName: "layerName",
    Body: map[string]any{
        "key": "value",
    },
}
client.Doc.Pages.SetName(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**request:** `cloudpdf.DocPagesSetNameRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Pages.RemoveName(DocID, LayerName, request) -> *cloudpdf.DocPagesRemoveNameResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.RemoveNamePagesRequest{
    DocID: "docId",
    LayerName: "layerName",
    Body: map[string]any{
        "key": "value",
    },
}
client.Doc.Pages.RemoveName(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**request:** `cloudpdf.DocPagesRemoveNameRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Redactions
<details><summary><code>client.Doc.Redactions.Apply(DocID, LayerName, request) -> *cloudpdf.DocRedactionsApplyResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DocRedactionsApplyRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Redactions.Apply(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**pages:** `[]*cloudpdf.PageRef` 
    
</dd>
</dl>

<dl>
<dd>

**annotations:** `[]*cloudpdf.AnnotationRef` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Signatures
<details><summary><code>client.Doc.Signatures.List(DocID, LayerName) -> *cloudpdf.DocSignaturesListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Describes the bytes the layer is over: the base version's signatures plus the layer's own edits as the last revision. Signed bytes (contents, digests, revision prefixes) are served per base version under /versions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ListSignaturesRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Signatures.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Signatures.Cancel(DocID, LayerName, SigningID) -> *cloudpdf.DocSignaturesCancelResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.CancelSignaturesRequest{
    DocID: "docId",
    LayerName: "layerName",
    SigningID: "signingId",
}
client.Doc.Signatures.Cancel(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**signingID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Signatures.Complete(DocID, LayerName, SigningID, request) -> *cloudpdf.DocSignaturesCompleteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

`cms` is the detached CMS over the prepared digest, base64. `expectedVersion` must be what prepare returned. Idempotent by signing id: the same CMS again answers `already-completed`. The new version is the layer's own: only this layer moves to it, and the document and every other layer stay as they were. Refetch the manifest after a completion.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DocSignaturesCompleteRequest{
    DocID: "docId",
    LayerName: "layerName",
    SigningID: "signingId",
    Cms: "cms",
    ExpectedVersion: &doc.DocSignaturesCompleteRequestExpectedVersion{
        BaseSha256: "baseSha256",
        EditsVersion: 1,
    },
}
client.Doc.Signatures.Complete(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**signingID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**cms:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**expectedVersion:** `*doc.DocSignaturesCompleteRequestExpectedVersion` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Signatures.Analysis(DocID, LayerName) -> *cloudpdf.DocSignaturesAnalysisResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Exactly one of `since.signature=<index>` or `since.revision=<index>`; the layer's pending edits are the end. `level=fill|annotate|lta|none` evaluates exploratorily and never becomes a verdict. For history between two base revisions use the version analysis.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.AnalysisSignaturesRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Signatures.Analysis(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**sinceSignature:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**sinceRevision:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**level:** `*doc.AnalysisSignaturesRequestLevel` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Signatures.Prepare(DocID, LayerName, request) -> *cloudpdf.DocSignaturesPrepareResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Multipart: a JSON `body` part (field, subFilter, digest, contentsSize, signer, certify, lock), naming the appearance PDF it may carry as `resources: { appearance: '<key>' }`, and that PDF as the part `resource:<key>`. A certification (`certify.permission`) additionally requires `doc.sign.certify`. The layer is read-only until the signing completes, is cancelled, or expires (15 minutes). Without a `field` the engine makes one of no size, under a name no other field has, and the answer names it in `field`. That needs `doc.sign` for the document. A document timestamp (`kind: 'timestamp'`) may leave it out since 3.3, a signature since 3.10. The signature is made over the layer's own base: the upload, or the version its last signature made.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.PrepareSignaturesRequest{
    DocID: "docId",
    LayerName: "layerName",
    File: strings.NewReader(
        "",
    ),
}
client.Doc.Signatures.Prepare(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Signatures.ValidationInfo(DocID, LayerName) -> *cloudpdf.DocSignaturesValidationInfoResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Each entry is one DER object, base64. It reads the layer as it is now, so entries stored and not yet sealed by a signature are among them. Arrived in 3.3.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ValidationInfoSignaturesRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Signatures.ValidationInfo(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Signatures.AddValidationInfo(DocID, LayerName, request) -> *cloudpdf.DocSignaturesAddValidationInfoResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Each entry is one DER object of at most 16 MiB, base64. An entry the file already holds, byte for byte, is not stored again: `added` counts the new ones. An entry that is not one DER object fails the request and nothing is stored; the error names it, as in `certificates[1]`. The server stores what it is given and asks no certificate authority: collect the answers first. It needs `doc.sign` for the document, not for a group of fields, and is refused after a certification that allows no changes. It cannot be undone, and it leaves undo for earlier changes as it was. Arrived in 3.3.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DocSignaturesAddValidationInfoRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Signatures.AddValidationInfo(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Names the change: 1 to 255 printable ASCII characters. A retry under the same key on the same layer answers with what the first request committed, and changes nothing.
    
</dd>
</dl>

<dl>
<dd>

**certificates:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**ocspResponses:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**crls:** `[]string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Versions
<details><summary><code>client.Doc.Versions.List(DocID, LayerName) -> *cloudpdf.DocVersionsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every completed signature makes a new version of its layer; another layer's versions are never listed. Never cached: the list grows.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.ListVersionsRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Versions.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Versions.Analysis(DocID, LayerName, Sha256) -> *cloudpdf.DocVersionsAnalysisResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Exactly one of `since.signature` / `since.revision`; `until=<revision>` defaults to the last. The same answer for every caller. A version never changes, but the rules that judge it can: with `engine`, the `analysis` value of the layer's head, a settled answer is `immutable`. Without it, or with another value, the answer is this server's own, with `no-store` and the current value in `EmbedPDF-Engine`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.AnalysisVersionsRequest{
    DocID: "docId",
    LayerName: "layerName",
    Sha256: "sha256",
}
client.Doc.Versions.Analysis(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**sha256:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**sinceSignature:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**sinceRevision:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**level:** `*doc.AnalysisVersionsRequestLevel` 
    
</dd>
</dl>

<dl>
<dd>

**until:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**engine:** `*string` — The `analysis` engine value from the layer's head (`engine.analysis`): the rules the answer is judged with. With it, a settled answer is cached.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Versions.Download(DocID, LayerName, Sha256) -> string</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.DownloadVersionsRequest{
    DocID: "docId",
    LayerName: "layerName",
    Sha256: "sha256",
}
client.Doc.Versions.Download(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**sha256:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Versions.Revision(DocID, LayerName, Sha256, Index) -> string</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.RevisionVersionsRequest{
    DocID: "docId",
    LayerName: "layerName",
    Sha256: "sha256",
    Index: 1,
}
client.Doc.Versions.Revision(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**sha256:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**index:** `int` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Versions.Signatures(DocID, LayerName, Sha256) -> *cloudpdf.DocVersionsSignaturesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A version never changes, but what the server reads from it can: with `engine`, the `signatures` value of the layer's head, the answer is `immutable`. Without it, or with another value, the answer is this server's own, with `no-store` and the current value in `EmbedPDF-Engine`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.SignaturesVersionsRequest{
    DocID: "docId",
    LayerName: "layerName",
    Sha256: "sha256",
}
client.Doc.Versions.Signatures(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**sha256:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**engine:** `*string` — The `signatures` engine value from the layer's head (`engine.signatures`): what the answer is computed with besides the file. With it, the answer is cached.
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Versions.SignatureContents(DocID, LayerName, Sha256, FieldKey) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

`fieldKey` is the field's fully qualified name, token-text encoded (the same encoding attachment keys use).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.SignatureContentsVersionsRequest{
    DocID: "docId",
    LayerName: "layerName",
    Sha256: "sha256",
    FieldKey: "fieldKey",
}
client.Doc.Versions.SignatureContents(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**sha256:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Versions.SignatureDigest(DocID, LayerName, Sha256, FieldKey, Algorithm) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What a CMS verifier compares its message digest to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &doc.SignatureDigestVersionsRequest{
    DocID: "docId",
    LayerName: "layerName",
    Sha256: "sha256",
    FieldKey: "fieldKey",
    Algorithm: doc.SignatureDigestVersionsRequestAlgorithmSha1,
}
client.Doc.Versions.SignatureDigest(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**sha256:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**fieldKey:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**algorithm:** `*doc.SignatureDigestVersionsRequestAlgorithm` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Fonts Programs
<details><summary><code>client.Doc.Fonts.Programs.Download(DocID, LayerName, DisplaySha256) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A document token needs any one of the listed capabilities: one that may write text in the document. A file the list says can't be downloaded (`canDownload: false`) is not found.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &fonts.DownloadProgramsRequest{
    DocID: "docId",
    LayerName: "layerName",
    DisplaySha256: "displaySha256",
}
client.Doc.Fonts.Programs.Download(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**displaySha256:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Doc.Fonts.Programs.Get(DocID, LayerName, DisplaySha256) -> cloudpdf.DocFontsProgramsGetResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &fonts.GetProgramsRequest{
    DocID: "docId",
    LayerName: "layerName",
    DisplaySha256: "displaySha256",
}
client.Doc.Fonts.Programs.Get(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**displaySha256:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Doc Metadata Custom
<details><summary><code>client.Doc.Metadata.Custom.Get(DocID, LayerName) -> cloudpdf.DocMetadataCustomGetResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &metadata.GetCustomRequest{
    DocID: "docId",
    LayerName: "layerName",
}
client.Doc.Metadata.Custom.Get(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**documentPassword:** `*string` — Base64-encoded password for an encrypted document. Valid only with the API token (403 anywhere else). An encrypted document answers 422 DocPasswordRequired when the header is absent. Viewer doc JWTs use the SDK password-session flow instead.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Documents Layers
<details><summary><code>client.Documents.Layers.List(TenantID, DocID) -> *cloudpdf.DocumentsLayersListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &documents.ListLayersRequest{
    TenantID: "tenantId",
    DocID: "docId",
}
client.Documents.Layers.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**grantID:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Documents.Layers.Delete(TenantID, DocID, LayerName) -> error</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &documents.DeleteLayersRequest{
    TenantID: "tenantId",
    DocID: "docId",
    LayerName: "layerName",
}
client.Documents.Layers.Delete(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**docID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**layerName:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Grants Visitors
<details><summary><code>client.Grants.Visitors.List(TenantID, GrantID) -> *cloudpdf.GrantsVisitorsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

An archived grant's visitors are listed too.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &grants.ListVisitorsRequest{
    TenantID: "tenantId",
    GrantID: "grantId",
}
client.Grants.Visitors.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**grantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Grants.Visitors.Delete(TenantID, GrantID, VisitorID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Their handle brings them back as a new visitor, who is asked again. Deleting a visitor already deleted changes nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &grants.DeleteVisitorsRequest{
    TenantID: "tenantId",
    GrantID: "grantId",
    VisitorID: "visitorId",
}
client.Grants.Visitors.Delete(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tenantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**grantID:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**visitorID:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

