# `rotating` Submodule <a name="`rotating` Submodule" id="@cdktn/provider-time.rotating"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### Rotating <a name="Rotating" id="@cdktn/provider-time.rotating.Rotating"></a>

- *Implements:* Constructs.IConstruct, Constructs.IDependable, Io.Cdktn.ITerraformResource, Io.Cdktn.ITerraformDependable, Io.Cdktn.ITerraformAddressable, Io.Cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/hashicorp/time/0.14.2/docs/resources/rotating | time_rotating}.

#### Initializers <a name="Initializers" id="@cdktn/provider-time.rotating.Rotating.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Time;

new Rotating(Construct Scope, string Id, RotatingConfig Config = null);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.Initializer.parameter.scope">Scope</a></code> | <code>Constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.Initializer.parameter.id">Id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.Initializer.parameter.config">Config</a></code> | <code><a href="#@cdktn/provider-time.rotating.RotatingConfig">RotatingConfig</a></code> | *No description.* |

---

##### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-time.rotating.Rotating.Initializer.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-time.rotating.Rotating.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `Config`<sup>Optional</sup> <a name="Config" id="@cdktn/provider-time.rotating.Rotating.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-time.rotating.RotatingConfig">RotatingConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.toString">ToString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.with">With</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.addOverride">AddOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.overrideLogicalId">OverrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.resetOverrideLogicalId">ResetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.toHclTerraform">ToHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.toMetadata">ToMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.toTerraform">ToTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.addDependsOn">AddDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.addMoveTarget">AddMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.hasResourceMove">HasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.importFrom">ImportFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.instanceFqn">InstanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.moveFromId">MoveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.moveTo">MoveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.moveToId">MoveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.resetRfc3339">ResetRfc3339</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.resetRotationDays">ResetRotationDays</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.resetRotationHours">ResetRotationHours</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.resetRotationMinutes">ResetRotationMinutes</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.resetRotationMonths">ResetRotationMonths</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.resetRotationRfc3339">ResetRotationRfc3339</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.resetRotationYears">ResetRotationYears</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.resetTriggers">ResetTriggers</a></code> | *No description.* |

---

##### `ToString` <a name="ToString" id="@cdktn/provider-time.rotating.Rotating.toString"></a>

```csharp
private string ToString()
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-time.rotating.Rotating.with"></a>

```csharp
private IConstruct With(params IMixin[] Mixins)
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `Mixins`<sup>Required</sup> <a name="Mixins" id="@cdktn/provider-time.rotating.Rotating.with.parameter.mixins"></a>

- *Type:* params Constructs.IMixin[]

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-time.rotating.Rotating.addOverride"></a>

```csharp
private void AddOverride(string Path, object Value)
```

###### `Path`<sup>Required</sup> <a name="Path" id="@cdktn/provider-time.rotating.Rotating.addOverride.parameter.path"></a>

- *Type:* string

---

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-time.rotating.Rotating.addOverride.parameter.value"></a>

- *Type:* object

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-time.rotating.Rotating.overrideLogicalId"></a>

```csharp
private void OverrideLogicalId(string NewLogicalId)
```

Overrides the auto-generated logical ID with a specific ID.

###### `NewLogicalId`<sup>Required</sup> <a name="NewLogicalId" id="@cdktn/provider-time.rotating.Rotating.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-time.rotating.Rotating.resetOverrideLogicalId"></a>

```csharp
private void ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-time.rotating.Rotating.toHclTerraform"></a>

```csharp
private object ToHclTerraform()
```

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-time.rotating.Rotating.toMetadata"></a>

```csharp
private object ToMetadata()
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-time.rotating.Rotating.toTerraform"></a>

```csharp
private object ToTerraform()
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-time.rotating.Rotating.addDependsOn"></a>

```csharp
private void AddDependsOn(ITerraformDependable Dependency)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `Dependency`<sup>Required</sup> <a name="Dependency" id="@cdktn/provider-time.rotating.Rotating.addDependsOn.parameter.dependency"></a>

- *Type:* Io.Cdktn.ITerraformDependable

---

##### `AddMoveTarget` <a name="AddMoveTarget" id="@cdktn/provider-time.rotating.Rotating.addMoveTarget"></a>

```csharp
private void AddMoveTarget(string MoveTarget)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-time.rotating.Rotating.addMoveTarget.parameter.moveTarget"></a>

- *Type:* string

The string move target that will correspond to this resource.

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-time.rotating.Rotating.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-time.rotating.Rotating.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-time.rotating.Rotating.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-time.rotating.Rotating.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-time.rotating.Rotating.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-time.rotating.Rotating.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-time.rotating.Rotating.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-time.rotating.Rotating.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-time.rotating.Rotating.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-time.rotating.Rotating.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-time.rotating.Rotating.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-time.rotating.Rotating.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-time.rotating.Rotating.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-time.rotating.Rotating.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-time.rotating.Rotating.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-time.rotating.Rotating.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-time.rotating.Rotating.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-time.rotating.Rotating.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `HasResourceMove` <a name="HasResourceMove" id="@cdktn/provider-time.rotating.Rotating.hasResourceMove"></a>

```csharp
private TerraformResourceMoveByTarget|TerraformResourceMoveById HasResourceMove()
```

##### `ImportFrom` <a name="ImportFrom" id="@cdktn/provider-time.rotating.Rotating.importFrom"></a>

```csharp
private void ImportFrom(string Id, TerraformProvider Provider = null)
```

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-time.rotating.Rotating.importFrom.parameter.id"></a>

- *Type:* string

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-time.rotating.Rotating.importFrom.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-time.rotating.Rotating.instanceFqn"></a>

```csharp
private string InstanceFqn(string|double Key)
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `Key`<sup>Required</sup> <a name="Key" id="@cdktn/provider-time.rotating.Rotating.instanceFqn.parameter.key"></a>

- *Type:* string|double

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-time.rotating.Rotating.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-time.rotating.Rotating.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `MoveFromId` <a name="MoveFromId" id="@cdktn/provider-time.rotating.Rotating.moveFromId"></a>

```csharp
private void MoveFromId(string Id)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-time.rotating.Rotating.moveFromId.parameter.id"></a>

- *Type:* string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `MoveTo` <a name="MoveTo" id="@cdktn/provider-time.rotating.Rotating.moveTo"></a>

```csharp
private void MoveTo(string MoveTarget, string|double Index = null)
```

Moves this resource to the target resource given by moveTarget.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-time.rotating.Rotating.moveTo.parameter.moveTarget"></a>

- *Type:* string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `Index`<sup>Optional</sup> <a name="Index" id="@cdktn/provider-time.rotating.Rotating.moveTo.parameter.index"></a>

- *Type:* string|double

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `MoveToId` <a name="MoveToId" id="@cdktn/provider-time.rotating.Rotating.moveToId"></a>

```csharp
private void MoveToId(string Id)
```

Moves this resource to the resource corresponding to "id".

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-time.rotating.Rotating.moveToId.parameter.id"></a>

- *Type:* string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `ResetRfc3339` <a name="ResetRfc3339" id="@cdktn/provider-time.rotating.Rotating.resetRfc3339"></a>

```csharp
private void ResetRfc3339()
```

##### `ResetRotationDays` <a name="ResetRotationDays" id="@cdktn/provider-time.rotating.Rotating.resetRotationDays"></a>

```csharp
private void ResetRotationDays()
```

##### `ResetRotationHours` <a name="ResetRotationHours" id="@cdktn/provider-time.rotating.Rotating.resetRotationHours"></a>

```csharp
private void ResetRotationHours()
```

##### `ResetRotationMinutes` <a name="ResetRotationMinutes" id="@cdktn/provider-time.rotating.Rotating.resetRotationMinutes"></a>

```csharp
private void ResetRotationMinutes()
```

##### `ResetRotationMonths` <a name="ResetRotationMonths" id="@cdktn/provider-time.rotating.Rotating.resetRotationMonths"></a>

```csharp
private void ResetRotationMonths()
```

##### `ResetRotationRfc3339` <a name="ResetRotationRfc3339" id="@cdktn/provider-time.rotating.Rotating.resetRotationRfc3339"></a>

```csharp
private void ResetRotationRfc3339()
```

##### `ResetRotationYears` <a name="ResetRotationYears" id="@cdktn/provider-time.rotating.Rotating.resetRotationYears"></a>

```csharp
private void ResetRotationYears()
```

##### `ResetTriggers` <a name="ResetTriggers" id="@cdktn/provider-time.rotating.Rotating.resetTriggers"></a>

```csharp
private void ResetTriggers()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.isConstruct">IsConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.isTerraformElement">IsTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.isTerraformResource">IsTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.generateConfigForImport">GenerateConfigForImport</a></code> | Generates CDKTN code for importing a Rotating resource upon running "cdktn plan <stack-name>". |

---

##### `IsConstruct` <a name="IsConstruct" id="@cdktn/provider-time.rotating.Rotating.isConstruct"></a>

```csharp
using Io.Cdktn.Providers.Time;

Rotating.IsConstruct(object X);
```

Checks if `x` is a construct.

Use this method instead of `instanceof` to properly detect `Construct`
instances, even when the construct library is symlinked.

Explanation: in JavaScript, multiple copies of the `constructs` library on
disk are seen as independent, completely different libraries. As a
consequence, the class `Construct` in each copy of the `constructs` library
is seen as a different class, and an instance of one class will not test as
`instanceof` the other class. `npm install` will not create installations
like this, but users may manually symlink construct libraries together or
use a monorepo tool: in those cases, multiple copies of the `constructs`
library can be accidentally installed, and `instanceof` will behave
unpredictably. It is safest to avoid using `instanceof`, and using
this type-testing method instead.

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-time.rotating.Rotating.isConstruct.parameter.x"></a>

- *Type:* object

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-time.rotating.Rotating.isTerraformElement"></a>

```csharp
using Io.Cdktn.Providers.Time;

Rotating.IsTerraformElement(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-time.rotating.Rotating.isTerraformElement.parameter.x"></a>

- *Type:* object

---

##### `IsTerraformResource` <a name="IsTerraformResource" id="@cdktn/provider-time.rotating.Rotating.isTerraformResource"></a>

```csharp
using Io.Cdktn.Providers.Time;

Rotating.IsTerraformResource(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-time.rotating.Rotating.isTerraformResource.parameter.x"></a>

- *Type:* object

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-time.rotating.Rotating.generateConfigForImport"></a>

```csharp
using Io.Cdktn.Providers.Time;

Rotating.GenerateConfigForImport(Construct Scope, string ImportToId, string ImportFromId, TerraformProvider Provider = null);
```

Generates CDKTN code for importing a Rotating resource upon running "cdktn plan <stack-name>".

###### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-time.rotating.Rotating.generateConfigForImport.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

###### `ImportToId`<sup>Required</sup> <a name="ImportToId" id="@cdktn/provider-time.rotating.Rotating.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the Rotating to import.

---

###### `ImportFromId`<sup>Required</sup> <a name="ImportFromId" id="@cdktn/provider-time.rotating.Rotating.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing Rotating that should be imported.

Refer to the {@link https://registry.terraform.io/providers/hashicorp/time/0.14.2/docs/resources/rotating#import | import section} in the documentation of this resource for the id to use

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-time.rotating.Rotating.generateConfigForImport.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

? Optional instance of the provider where the Rotating to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.node">Node</a></code> | <code>Constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.cdktfStack">CdktfStack</a></code> | <code>Io.Cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>System.Collections.Generic.IDictionary<string, object></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.terraformResourceType">TerraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>Io.Cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.dependsOn">DependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.day">Day</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.hour">Hour</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.minute">Minute</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.month">Month</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.second">Second</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.unix">Unix</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.year">Year</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rfc3339Input">Rfc3339Input</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationDaysInput">RotationDaysInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationHoursInput">RotationHoursInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationMinutesInput">RotationMinutesInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationMonthsInput">RotationMonthsInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationRfc3339Input">RotationRfc3339Input</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationYearsInput">RotationYearsInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.triggersInput">TriggersInput</a></code> | <code>System.Collections.Generic.IDictionary<string, string></code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rfc3339">Rfc3339</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationDays">RotationDays</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationHours">RotationHours</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationMinutes">RotationMinutes</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationMonths">RotationMonths</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationRfc3339">RotationRfc3339</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.rotationYears">RotationYears</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.triggers">Triggers</a></code> | <code>System.Collections.Generic.IDictionary<string, string></code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-time.rotating.Rotating.property.node"></a>

```csharp
public Node Node { get; }
```

- *Type:* Constructs.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-time.rotating.Rotating.property.cdktfStack"></a>

```csharp
public TerraformStack CdktfStack { get; }
```

- *Type:* Io.Cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-time.rotating.Rotating.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-time.rotating.Rotating.property.friendlyUniqueId"></a>

```csharp
public string FriendlyUniqueId { get; }
```

- *Type:* string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-time.rotating.Rotating.property.terraformMetaArguments"></a>

```csharp
public System.Collections.Generic.IDictionary<string, object> TerraformMetaArguments { get; }
```

- *Type:* System.Collections.Generic.IDictionary<string, object>

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-time.rotating.Rotating.property.terraformResourceType"></a>

```csharp
public string TerraformResourceType { get; }
```

- *Type:* string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-time.rotating.Rotating.property.terraformGeneratorMetadata"></a>

```csharp
public TerraformProviderGeneratorMetadata TerraformGeneratorMetadata { get; }
```

- *Type:* Io.Cdktn.TerraformProviderGeneratorMetadata

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-time.rotating.Rotating.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-time.rotating.Rotating.property.count"></a>

```csharp
public double|TerraformCount Count { get; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-time.rotating.Rotating.property.dependsOn"></a>

```csharp
public string[] DependsOn { get; }
```

- *Type:* string[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-time.rotating.Rotating.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-time.rotating.Rotating.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-time.rotating.Rotating.property.provider"></a>

```csharp
public TerraformProvider Provider { get; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-time.rotating.Rotating.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `Day`<sup>Required</sup> <a name="Day" id="@cdktn/provider-time.rotating.Rotating.property.day"></a>

```csharp
public double Day { get; }
```

- *Type:* double

---

##### `Hour`<sup>Required</sup> <a name="Hour" id="@cdktn/provider-time.rotating.Rotating.property.hour"></a>

```csharp
public double Hour { get; }
```

- *Type:* double

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-time.rotating.Rotating.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `Minute`<sup>Required</sup> <a name="Minute" id="@cdktn/provider-time.rotating.Rotating.property.minute"></a>

```csharp
public double Minute { get; }
```

- *Type:* double

---

##### `Month`<sup>Required</sup> <a name="Month" id="@cdktn/provider-time.rotating.Rotating.property.month"></a>

```csharp
public double Month { get; }
```

- *Type:* double

---

##### `Second`<sup>Required</sup> <a name="Second" id="@cdktn/provider-time.rotating.Rotating.property.second"></a>

```csharp
public double Second { get; }
```

- *Type:* double

---

##### `Unix`<sup>Required</sup> <a name="Unix" id="@cdktn/provider-time.rotating.Rotating.property.unix"></a>

```csharp
public double Unix { get; }
```

- *Type:* double

---

##### `Year`<sup>Required</sup> <a name="Year" id="@cdktn/provider-time.rotating.Rotating.property.year"></a>

```csharp
public double Year { get; }
```

- *Type:* double

---

##### `Rfc3339Input`<sup>Optional</sup> <a name="Rfc3339Input" id="@cdktn/provider-time.rotating.Rotating.property.rfc3339Input"></a>

```csharp
public string Rfc3339Input { get; }
```

- *Type:* string

---

##### `RotationDaysInput`<sup>Optional</sup> <a name="RotationDaysInput" id="@cdktn/provider-time.rotating.Rotating.property.rotationDaysInput"></a>

```csharp
public double RotationDaysInput { get; }
```

- *Type:* double

---

##### `RotationHoursInput`<sup>Optional</sup> <a name="RotationHoursInput" id="@cdktn/provider-time.rotating.Rotating.property.rotationHoursInput"></a>

```csharp
public double RotationHoursInput { get; }
```

- *Type:* double

---

##### `RotationMinutesInput`<sup>Optional</sup> <a name="RotationMinutesInput" id="@cdktn/provider-time.rotating.Rotating.property.rotationMinutesInput"></a>

```csharp
public double RotationMinutesInput { get; }
```

- *Type:* double

---

##### `RotationMonthsInput`<sup>Optional</sup> <a name="RotationMonthsInput" id="@cdktn/provider-time.rotating.Rotating.property.rotationMonthsInput"></a>

```csharp
public double RotationMonthsInput { get; }
```

- *Type:* double

---

##### `RotationRfc3339Input`<sup>Optional</sup> <a name="RotationRfc3339Input" id="@cdktn/provider-time.rotating.Rotating.property.rotationRfc3339Input"></a>

```csharp
public string RotationRfc3339Input { get; }
```

- *Type:* string

---

##### `RotationYearsInput`<sup>Optional</sup> <a name="RotationYearsInput" id="@cdktn/provider-time.rotating.Rotating.property.rotationYearsInput"></a>

```csharp
public double RotationYearsInput { get; }
```

- *Type:* double

---

##### `TriggersInput`<sup>Optional</sup> <a name="TriggersInput" id="@cdktn/provider-time.rotating.Rotating.property.triggersInput"></a>

```csharp
public System.Collections.Generic.IDictionary<string, string> TriggersInput { get; }
```

- *Type:* System.Collections.Generic.IDictionary<string, string>

---

##### `Rfc3339`<sup>Required</sup> <a name="Rfc3339" id="@cdktn/provider-time.rotating.Rotating.property.rfc3339"></a>

```csharp
public string Rfc3339 { get; }
```

- *Type:* string

---

##### `RotationDays`<sup>Required</sup> <a name="RotationDays" id="@cdktn/provider-time.rotating.Rotating.property.rotationDays"></a>

```csharp
public double RotationDays { get; }
```

- *Type:* double

---

##### `RotationHours`<sup>Required</sup> <a name="RotationHours" id="@cdktn/provider-time.rotating.Rotating.property.rotationHours"></a>

```csharp
public double RotationHours { get; }
```

- *Type:* double

---

##### `RotationMinutes`<sup>Required</sup> <a name="RotationMinutes" id="@cdktn/provider-time.rotating.Rotating.property.rotationMinutes"></a>

```csharp
public double RotationMinutes { get; }
```

- *Type:* double

---

##### `RotationMonths`<sup>Required</sup> <a name="RotationMonths" id="@cdktn/provider-time.rotating.Rotating.property.rotationMonths"></a>

```csharp
public double RotationMonths { get; }
```

- *Type:* double

---

##### `RotationRfc3339`<sup>Required</sup> <a name="RotationRfc3339" id="@cdktn/provider-time.rotating.Rotating.property.rotationRfc3339"></a>

```csharp
public string RotationRfc3339 { get; }
```

- *Type:* string

---

##### `RotationYears`<sup>Required</sup> <a name="RotationYears" id="@cdktn/provider-time.rotating.Rotating.property.rotationYears"></a>

```csharp
public double RotationYears { get; }
```

- *Type:* double

---

##### `Triggers`<sup>Required</sup> <a name="Triggers" id="@cdktn/provider-time.rotating.Rotating.property.triggers"></a>

```csharp
public System.Collections.Generic.IDictionary<string, string> Triggers { get; }
```

- *Type:* System.Collections.Generic.IDictionary<string, string>

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-time.rotating.Rotating.property.tfResourceType">TfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-time.rotating.Rotating.property.tfResourceType"></a>

```csharp
public string TfResourceType { get; }
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### RotatingConfig <a name="RotatingConfig" id="@cdktn/provider-time.rotating.RotatingConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-time.rotating.RotatingConfig.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Time;

new RotatingConfig {
    SSHProvisionerConnection|WinrmProvisionerConnection Connection = null,
    double|TerraformCount Count = null,
    ITerraformDependable[] DependsOn = null,
    ITerraformIterator ForEach = null,
    TerraformResourceLifecycle Lifecycle = null,
    TerraformProvider Provider = null,
    (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners = null,
    string Rfc3339 = null,
    double RotationDays = null,
    double RotationHours = null,
    double RotationMinutes = null,
    double RotationMonths = null,
    string RotationRfc3339 = null,
    double RotationYears = null,
    System.Collections.Generic.IDictionary<string, string> Triggers = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.dependsOn">DependsOn</a></code> | <code>Io.Cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.rfc3339">Rfc3339</a></code> | <code>string</code> | Base timestamp in [RFC3339](https://datatracker.ietf.org/doc/html/rfc3339#section-5.8) format (see [RFC3339 time string](https://tools.ietf.org/html/rfc3339#section-5.8) e.g., `YYYY-MM-DDTHH:MM:SSZ`). Defaults to the current time. |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.rotationDays">RotationDays</a></code> | <code>double</code> | Number of days to add to the base timestamp to configure the rotation timestamp. |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.rotationHours">RotationHours</a></code> | <code>double</code> | Number of hours to add to the base timestamp to configure the rotation timestamp. |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.rotationMinutes">RotationMinutes</a></code> | <code>double</code> | Number of minutes to add to the base timestamp to configure the rotation timestamp. |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.rotationMonths">RotationMonths</a></code> | <code>double</code> | Number of months to add to the base timestamp to configure the rotation timestamp. |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.rotationRfc3339">RotationRfc3339</a></code> | <code>string</code> | Configure the rotation timestamp with an [RFC3339](https://datatracker.ietf.org/doc/html/rfc3339#section-5.8) format of the offset timestamp. When the current time has passed the rotation timestamp, the resource will trigger recreation. At least one of the 'rotation_' arguments must be configured. |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.rotationYears">RotationYears</a></code> | <code>double</code> | Number of years to add to the base timestamp to configure the rotation timestamp. |
| <code><a href="#@cdktn/provider-time.rotating.RotatingConfig.property.triggers">Triggers</a></code> | <code>System.Collections.Generic.IDictionary<string, string></code> | Arbitrary map of values that, when changed, will trigger a new base timestamp value to be saved. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-time.rotating.RotatingConfig.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; set; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-time.rotating.RotatingConfig.property.count"></a>

```csharp
public double|TerraformCount Count { get; set; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-time.rotating.RotatingConfig.property.dependsOn"></a>

```csharp
public ITerraformDependable[] DependsOn { get; set; }
```

- *Type:* Io.Cdktn.ITerraformDependable[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-time.rotating.RotatingConfig.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; set; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-time.rotating.RotatingConfig.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; set; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-time.rotating.RotatingConfig.property.provider"></a>

```csharp
public TerraformProvider Provider { get; set; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-time.rotating.RotatingConfig.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; set; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `Rfc3339`<sup>Optional</sup> <a name="Rfc3339" id="@cdktn/provider-time.rotating.RotatingConfig.property.rfc3339"></a>

```csharp
public string Rfc3339 { get; set; }
```

- *Type:* string

Base timestamp in [RFC3339](https://datatracker.ietf.org/doc/html/rfc3339#section-5.8) format (see [RFC3339 time string](https://tools.ietf.org/html/rfc3339#section-5.8) e.g., `YYYY-MM-DDTHH:MM:SSZ`). Defaults to the current time.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/time/0.14.2/docs/resources/rotating#rfc3339 | Rotating#rfc3339}

---

##### `RotationDays`<sup>Optional</sup> <a name="RotationDays" id="@cdktn/provider-time.rotating.RotatingConfig.property.rotationDays"></a>

```csharp
public double RotationDays { get; set; }
```

- *Type:* double

Number of days to add to the base timestamp to configure the rotation timestamp.

When the current time has passed the rotation timestamp, the resource will trigger recreation. At least one of the 'rotation_' arguments must be configured.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/time/0.14.2/docs/resources/rotating#rotation_days | Rotating#rotation_days}

---

##### `RotationHours`<sup>Optional</sup> <a name="RotationHours" id="@cdktn/provider-time.rotating.RotatingConfig.property.rotationHours"></a>

```csharp
public double RotationHours { get; set; }
```

- *Type:* double

Number of hours to add to the base timestamp to configure the rotation timestamp.

When the current time has passed the rotation timestamp, the resource will trigger recreation. At least one of the 'rotation_' arguments must be configured.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/time/0.14.2/docs/resources/rotating#rotation_hours | Rotating#rotation_hours}

---

##### `RotationMinutes`<sup>Optional</sup> <a name="RotationMinutes" id="@cdktn/provider-time.rotating.RotatingConfig.property.rotationMinutes"></a>

```csharp
public double RotationMinutes { get; set; }
```

- *Type:* double

Number of minutes to add to the base timestamp to configure the rotation timestamp.

When the current time has passed the rotation timestamp, the resource will trigger recreation. At least one of the 'rotation_' arguments must be configured.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/time/0.14.2/docs/resources/rotating#rotation_minutes | Rotating#rotation_minutes}

---

##### `RotationMonths`<sup>Optional</sup> <a name="RotationMonths" id="@cdktn/provider-time.rotating.RotatingConfig.property.rotationMonths"></a>

```csharp
public double RotationMonths { get; set; }
```

- *Type:* double

Number of months to add to the base timestamp to configure the rotation timestamp.

When the current time has passed the rotation timestamp, the resource will trigger recreation. At least one of the 'rotation_' arguments must be configured.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/time/0.14.2/docs/resources/rotating#rotation_months | Rotating#rotation_months}

---

##### `RotationRfc3339`<sup>Optional</sup> <a name="RotationRfc3339" id="@cdktn/provider-time.rotating.RotatingConfig.property.rotationRfc3339"></a>

```csharp
public string RotationRfc3339 { get; set; }
```

- *Type:* string

Configure the rotation timestamp with an [RFC3339](https://datatracker.ietf.org/doc/html/rfc3339#section-5.8) format of the offset timestamp. When the current time has passed the rotation timestamp, the resource will trigger recreation. At least one of the 'rotation_' arguments must be configured.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/time/0.14.2/docs/resources/rotating#rotation_rfc3339 | Rotating#rotation_rfc3339}

---

##### `RotationYears`<sup>Optional</sup> <a name="RotationYears" id="@cdktn/provider-time.rotating.RotatingConfig.property.rotationYears"></a>

```csharp
public double RotationYears { get; set; }
```

- *Type:* double

Number of years to add to the base timestamp to configure the rotation timestamp.

When the current time has passed the rotation timestamp, the resource will trigger recreation. At least one of the 'rotation_' arguments must be configured.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/time/0.14.2/docs/resources/rotating#rotation_years | Rotating#rotation_years}

---

##### `Triggers`<sup>Optional</sup> <a name="Triggers" id="@cdktn/provider-time.rotating.RotatingConfig.property.triggers"></a>

```csharp
public System.Collections.Generic.IDictionary<string, string> Triggers { get; set; }
```

- *Type:* System.Collections.Generic.IDictionary<string, string>

Arbitrary map of values that, when changed, will trigger a new base timestamp value to be saved.

These conditions recreate the resource in addition to other rotation arguments. See [the main provider documentation](../index.md) for more information.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/time/0.14.2/docs/resources/rotating#triggers | Rotating#triggers}

---



