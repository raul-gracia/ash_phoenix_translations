# AshPhoenixTranslations Security Audit Report
**Framework-Specific Security Review for Elixir/Phoenix/Ash**

**Date:** 2025-10-17
**Version:** 1.0.0
**Auditor:** ElixirPhoenixAshExpert (Claude Code)

---

## Executive Summary

This comprehensive security audit reviewed the AshPhoenixTranslations library through the lens of Elixir/Phoenix/Ash framework-specific security concerns. The audit examined atom exhaustion risks, SQL injection vectors, XSS vulnerabilities, policy enforcement, and Ash-specific security patterns.

**Overall Security Posture:** 🟡 **MODERATE** with critical improvements needed

### Critical Findings Summary
- **🔴 CRITICAL:** 37 instances of `String.to_atom/1` creating atom exhaustion risk
- **🟡 HIGH:** XSS vulnerabilities in HTML helper functions (partially mitigated)
- **🟡 HIGH:** Missing comprehensive authorization tests
- **🟢 MEDIUM:** Policy check implementation needs hardening
- **🟢 LOW:** No SQL injection vulnerabilities found (good use of Ecto)

---

## 1. Atom Exhaustion Vulnerabilities (CRITICAL 🔴)

### 1.1 Dangerous Pattern: Uncontrolled Atom Creation

**Issue:** Multiple locations use `String.to_atom/1` on user-controlled input, which can exhaust the atom table and crash the VM.

**Severity:** 🔴 **CRITICAL**

**Impact:** Denial of Service (DoS) - Attackers can exhaust the atom table (limited to ~1 million atoms) and crash the BEAM VM, affecting the entire application.

#### Affected Locations (37 instances found):

##### **CSV Import Operations** (HIGH RISK - User File Input)
```elixir
# lib/ash_phoenix_translations/changes/import_translations.ex:66-67
attr_key = String.to_atom(String.trim(attribute))      # ❌ DANGEROUS
locale_key = String.to_atom(String.trim(locale))       # ❌ DANGEROUS
```
**Risk:** Users can upload CSV files with arbitrary field names and locales, creating unlimited atoms.

##### **Mix Task Imports** (HIGH RISK - CLI User Input)
```elixir
# lib/mix/tasks/ash_phoenix_translations.import.ex:130-131
field: String.to_atom(row["field"])                     # ❌ DANGEROUS
locale: String.to_atom(row["locale"] || default_locale) # ❌ DANGEROUS

# lib/mix/tasks/ash_phoenix_translations.import.ex:148-149
field: String.to_atom(t["field"])                       # ❌ DANGEROUS
locale: String.to_atom(t["locale"] || default_locale)   # ❌ DANGEROUS
```

##### **JSON API Endpoints** (HIGH RISK - API User Input)
```elixir
# lib/ash_phoenix_translations/json_api.ex:92
String.to_atom(locale)                                  # ❌ DANGEROUS

# lib/ash_phoenix_translations/json_api.ex:123
lang |> String.trim() |> String.split("-") |> List.first() |> String.to_atom()  # ❌ DANGEROUS

# lib/ash_phoenix_translations/json_api.ex:179
key_atom = String.to_atom(key)                          # ❌ DANGEROUS

# lib/ash_phoenix_translations/json_api.ex:192
locale_atom = String.to_atom(locale)                    # ❌ DANGEROUS
```

##### **GraphQL Operations** (HIGH RISK - API User Input)
```elixir
# lib/ash_phoenix_translations/graphql.ex:312
{:ok, String.to_atom(locale)}                           # ❌ DANGEROUS
```

##### **Controller Operations** (MODERATE RISK - Web Request Input)
```elixir
# lib/ash_phoenix_translations/controller.ex:149
ArgumentError -> String.to_atom(field_string)           # ❌ DANGEROUS (fallback)
```

##### **LiveView Example** (MODERATE RISK - Documentation)
```elixir
# lib/ash_phoenix_translations.ex:249
socket = AshPhoenixTranslations.update_locale(socket, String.to_atom(locale))  # ❌ DANGEROUS
```
**Risk:** If developers copy this example code, they'll introduce atom exhaustion in production.

#### Safe Pattern Found (✅ GOOD)
```elixir
# lib/ash_phoenix_translations/helpers.ex:173
String.to_existing_atom(locale)  # ✅ SAFE - Only converts existing atoms
rescue
  ArgumentError -> :en            # ✅ SAFE - Fallback to default
```

### 1.2 Recommendations

#### Immediate Actions (Required before release):

1. **Whitelist-Based Validation**
```elixir
# Add to lib/ash_phoenix_translations/locale_validator.ex
defmodule AshPhoenixTranslations.LocaleValidator do
  @valid_locales ~w(en es fr de it pt ja zh ko ar ru)a

  def validate_locale(locale) when locale in @valid_locales, do: {:ok, locale}
  def validate_locale(locale) when is_binary(locale) do
    case String.to_existing_atom(locale) do
      atom when atom in @valid_locales -> {:ok, atom}
      _ -> {:error, :invalid_locale}
    end
  rescue
    ArgumentError -> {:error, :invalid_locale}
  end

  def validate_field(field, resource_module) do
    valid_fields =
      AshPhoenixTranslations.Info.translatable_attributes(resource_module)
      |> Enum.map(& &1.name)

    case String.to_existing_atom(field) do
      atom when atom in valid_fields -> {:ok, atom}
      _ -> {:error, :invalid_field}
    end
  rescue
    ArgumentError -> {:error, :invalid_field}
  end
end
```

2. **Update All String.to_atom/1 Calls**
Replace with validated conversion:
```elixir
# BEFORE (❌ DANGEROUS)
locale_key = String.to_atom(String.trim(locale))

# AFTER (✅ SAFE)
case LocaleValidator.validate_locale(String.trim(locale)) do
  {:ok, locale_key} -> # proceed
  {:error, _} ->
    Logger.warning("Invalid locale rejected", locale: locale)
    raise Ash.Error.Invalid.InvalidArgument
end
```

3. **Configuration-Based Locale Registry**
```elixir
# config/config.exs
config :ash_phoenix_translations,
  supported_locales: [:en, :es, :fr, :de, :it, :pt, :ja, :zh, :ko, :ar, :ru],
  enforce_locale_whitelist: true
```

4. **Add Runtime Validation in DSL**
Update transformer to validate locales at compile time:
```elixir
# In AddTranslationStorage transformer
defp validate_locale_atoms(attrs) do
  supported = Application.get_env(:ash_phoenix_translations, :supported_locales, [:en])

  Enum.each(attrs, fn attr ->
    Enum.each(attr.locales, fn locale ->
      unless locale in supported do
        raise Spark.Error.DslError,
          module: __MODULE__,
          message: "Unsupported locale #{inspect(locale)}. Add to :supported_locales config."
      end
    end)
  end)
end
```

---

## 2. Cross-Site Scripting (XSS) Vulnerabilities (HIGH 🟡)

### 2.1 HTML Helper Functions with Phoenix.HTML.raw/1

**Severity:** 🟡 **HIGH**

**Issue:** Multiple helper functions use `Phoenix.HTML.raw/1` to render HTML, which bypasses Phoenix's automatic XSS protection.

#### Affected Functions:

##### **Translation Inputs** (MEDIUM RISK)
```elixir
# lib/ash_phoenix_translations/helpers.ex:276
HTML.raw("<div class=\"translation-inputs\">#{Enum.join(items, "")}</div>")
```
**Risk:** If `items` contains unescaped user content, XSS is possible.

**Mitigation Status:** ✅ **PARTIALLY MITIGATED** - The function generates form inputs, not user content directly.

##### **Translation Status Badges** (MEDIUM RISK)
```elixir
# lib/ash_phoenix_translations/helpers.ex:336-339
"<span class=\"badge badge-#{status}\">#{String.upcase(to_string(locale))} #{icon}</span>"
HTML.raw("<div class=\"translation-status\">#{badges}</div>")
```
**Risk:** `locale` converted to string and uppercased, but not HTML-escaped.

**Attack Vector:**
```elixir
# Malicious locale name (if somehow injected)
locale = :"<script>alert('xss')</script>"
# Would render: <span>...<<SCRIPT>ALERT('XSS')</SCRIPT> ✓</span>
```

**Mitigation Status:** 🟡 **LOW RISK IN PRACTICE** - Locales are atoms defined at compile time, not user input. However, defense-in-depth requires escaping.

##### **Language Switcher** (MEDIUM RISK)
```elixir
# lib/ash_phoenix_translations/helpers.ex:100
"<li class=\"#{class}\"><a href=\"#{locale_url(conn, locale_str)}\"
   data-locale=\"#{locale_str}\">#{HTML.html_escape(locale_name(locale))}</a></li>"
HTML.raw("<ul class=\"#{opts[:class] || "language-switcher"}\">#{items}</ul>")
```
**Mitigation Status:** ✅ **MOSTLY SAFE** - `locale_name(locale)` is properly escaped. However, `locale_str` in `href` and `data-locale` attributes is not escaped.

**Potential Issue:** If `opts[:class]` comes from user input, it could inject HTML attributes:
```elixir
# Malicious input
opts = [class: "switcher\" onload=\"alert('xss')"]
# Renders: <ul class="switcher" onload="alert('xss')">
```

##### **Translation Input Fields** (LOW RISK)
```elixir
# lib/ash_phoenix_translations/helpers.ex:297-304
HTML.raw("""
<div class="field">
  <label for="#{field_id}">#{HTML.html_escape(label_text)}</label>
  <input type="text" id="#{field_id}" name="#{field_html_name}"
         class="#{opts[:class]}" placeholder="#{HTML.html_escape(opts[:placeholder] || "")}"
         value="#{HTML.html_escape(value || "")}">
</div>
""")
```
**Mitigation Status:** ✅ **SAFE** - User content is properly escaped. `field_id` and `field_html_name` come from Phoenix.HTML.Form which generates safe values.

**Issue:** `opts[:class]` is not escaped, allowing attribute injection if user-controlled.

### 2.2 Raw Translation Helper (BY DESIGN, BUT RISKY)

**Function:** `raw_t/3` - Documented as intentionally dangerous
```elixir
# lib/ash_phoenix_translations/helpers.ex:134-141
def raw_t(resource, field, opts \\ []) do
  content = t(resource, field, opts)
  if @phoenix_html_available do
    HTML.raw(content)  # ⚠️ Intentionally bypasses escaping
  else
    content
  end
end
```

**Mitigation Status:** ✅ **ACCEPTABLE** - Extensively documented with security warnings (lines 88-133). Clear guidance on safe vs. unsafe usage.

**Recommendation:** Consider adding a compile-time warning:
```elixir
@deprecated "Use t/3 unless you absolutely need raw HTML. See security docs."
def raw_t(resource, field, opts \\ []) do
  # ... implementation
end
```

### 2.3 Recommendations

1. **Escape All HTML Attribute Values**
```elixir
# Add helper function
defp html_attr_escape(value) do
  value
  |> to_string()
  |> Phoenix.HTML.html_escape()
  |> Phoenix.HTML.safe_to_string()
end

# Use in all attribute interpolations
"<div class=\"#{html_attr_escape(opts[:class])}\">..."
```

2. **Use Phoenix.HTML.Tag for Generation**
Replace manual HTML generation with `Phoenix.HTML.Tag.content_tag/3`:
```elixir
# BEFORE
HTML.raw("<div class=\"#{opts[:class]}\">#{content}</div>")

# AFTER
content_tag(:div, content, class: opts[:class])
```

3. **Add Security Test Suite**
```elixir
# test/security/xss_test.exs
test "helpers escape malicious class attributes" do
  malicious_class = "valid\" onload=\"alert('xss')"
  opts = [class: malicious_class]

  html = language_switcher(conn, Product, opts)
  html_string = Phoenix.HTML.safe_to_string(html)

  refute html_string =~ "onload="
  refute html_string =~ "alert"
end
```

---

## 3. Ash Framework Security (MEDIUM 🟢)

### 3.1 Policy Check Implementation

**File:** `lib/ash_phoenix_translations/policy_check.ex`

#### Current Implementation Analysis:

##### ✅ **STRENGTHS:**
1. Uses `Ash.Policy.SimpleCheck` behavior correctly
2. Separates view, edit, and approval policies
3. Default-deny for edit operations (line 67)
4. Role-based access control properly implemented

##### 🟡 **CONCERNS:**

**3.1.1 Default-Allow for Other Actions**
```elixir
# Line 37-39
_ ->
  # Default to allowing other actions
  true
```
**Risk:** Any action not explicitly handled defaults to ALLOW. This violates principle of least privilege.

**Recommendation:**
```elixir
_ ->
  # Default DENY - explicit allow required
  Logger.warning("Translation policy: unknown action denied",
    action: action.name,
    resource: action.resource
  )
  false
```

**3.1.2 Weak View Policy Default**
```elixir
# Line 44
defp check_view_policy(_actor, _action, nil), do: true  # ⚠️ Default allow
defp check_view_policy(_actor, _action, :public), do: true
```
**Risk:** When view policy is not configured (nil), defaults to public access.

**Recommendation:**
```elixir
defp check_view_policy(_actor, _action, nil) do
  # Require explicit policy configuration
  raise Ash.Error.Framework.ConfigurationError,
    message: "Translation view policy must be explicitly configured"
end
```

**3.1.3 Actor Structure Assumptions**
```elixir
# Lines 48, 70, 74, 84, 103
actor[:role] == :admin
actor[:id]
actor[:assigned_locales]
```
**Risk:** Assumes actor is a map/keyword list with specific keys. No validation if actor is nil or has different structure.

**Recommendation:**
```elixir
defp has_role?(nil, _role), do: false
defp has_role?(actor, role) when is_map(actor) or is_list(actor) do
  case Access.fetch(actor, :role) do
    {:ok, ^role} -> true
    _ -> false
  end
end
defp has_role?(_actor, _role), do: false
```

**3.1.4 Custom Policy Module Execution**
```elixir
# Lines 63, 87
policy_module.authorized?(actor, action, action.resource)
```
**Risk:** No validation that `policy_module` is a valid module or has the required function.

**Recommendation:**
```elixir
defp check_custom_policy(actor, action, policy_module) do
  if Code.ensure_loaded?(policy_module) &&
     function_exported?(policy_module, :authorized?, 3) do
    policy_module.authorized?(actor, action, action.resource)
  else
    Logger.error("Invalid custom policy module", module: policy_module)
    false
  end
end
```

### 3.2 Action Security

**Analysis of Translation Actions:**

#### ✅ **GOOD:** No wildcard `accept` lists found
The transformers don't use `accept: :*` which would allow mass assignment.

#### ✅ **GOOD:** Authorization enforced
Actions require explicit policy checks (SetupTranslationPolicies transformer).

#### 🟡 **CONCERN:** `authorize?: false` in Main Module
```elixir
# lib/ash_phoenix_translations.ex:275
|> Ash.load!(calculations, authorize?: false, context: %{locale: locale})
```
**Risk:** Bypasses authorization for loading calculations.

**Justification:** This is likely intentional - translations are loaded after the resource itself has been authorized. The calculation doesn't change the resource, just formats existing data.

**Recommendation:** Add comment explaining the bypass:
```elixir
# Authorization already checked on resource load;
# calculation only formats existing authorized data
|> Ash.load!(calculations, authorize?: false, context: %{locale: locale})
```

### 3.3 Calculation Security

**File:** `lib/ash_phoenix_translations/calculations/database_translation.ex`

#### Security Analysis:

✅ **SAFE:** Calculations only read from already-loaded resource data:
```elixir
# Line 33-34
storage_field = :"#{attribute_name}_translations"
translations = Map.get(record, storage_field, %{})
```

**No SQL generation:** The calculation doesn't implement `expression/2`, so it runs in Elixir memory, not in SQL. This prevents SQL injection entirely.

**Locale source:** Locale comes from context (line 29), which should be controlled by the application, not direct user input.

### 3.4 Recommendations

1. **Add Comprehensive Policy Tests**
```elixir
# test/security/policy_test.exs
describe "translation policy enforcement" do
  test "denies edit without admin role" do
    user = %{id: 1, role: :user}
    assert_raise Ash.Error.Forbidden, fn ->
      Product
      |> Ash.Changeset.for_update(:update_translation, %{
        attribute: :name,
        locale: :es,
        value: "Producto"
      }, actor: user)
      |> Ash.update!()
    end
  end

  test "denies view when policy is authenticated and no actor" do
    # Set view_policy: :authenticated in resource
    assert_raise Ash.Error.Forbidden, fn ->
      Product
      |> Ash.Query.for_read(:read, actor: nil)
      |> Ash.read!()
    end
  end

  test "prevents custom policy bypass with invalid module" do
    # Test that invalid custom policy modules fail safely
  end
end
```

2. **Add Policy Audit Logging**
```elixir
defmodule AshPhoenixTranslations.PolicyCheck do
  def match?(actor, context, options) do
    result = do_match?(actor, context, options)

    Logger.info("Translation policy check",
      actor: actor[:id],
      action: context.action.name,
      result: result,
      resource: context.action.resource
    )

    result
  end
end
```

---

## 4. SQL Injection (LOW RISK ✅)

### 4.1 Analysis

✅ **NO SQL INJECTION VULNERABILITIES FOUND**

**Reasons:**
1. **No Raw SQL:** No use of `Ecto.Adapters.SQL.query!` with string interpolation
2. **Proper Ecto Usage:** All database interactions use Ecto's query builder with parameterization
3. **No String-Based Queries:** Calculations that could run in SQL don't implement `expression/2`

**Example of Safe Pattern:**
```elixir
# Calculations run in Elixir, not SQL
def calculate(records, opts, context) do
  # Line 32-42: All processing in Elixir memory
  Enum.map(records, fn record ->
    storage_field = :"#{attribute_name}_translations"
    translations = Map.get(record, storage_field, %{})
    # ...
  end)
end
```

### 4.2 Database Backend Security

**JSONB Storage:** Uses PostgreSQL JSONB columns safely:
```elixir
# Transformer adds storage with proper typing
Builder.add_new_attribute(dsl_state, storage_name, :map,
  default: %{},
  constraints: [fields: fields]
)
```
Ecto handles JSONB serialization/deserialization safely.

---

## 5. Phoenix Framework Security

### 5.1 Session Security

#### ✅ **GOOD:** Safe Session Access
```elixir
# lib/ash_phoenix_translations.ex:282
conn.private[:plug_session_fetch] && Plug.Conn.get_session(conn, :locale)
```
Checks if session is fetched before accessing it, preventing errors.

#### ✅ **GOOD:** No Session Injection
Locale is validated before storage (when using safe patterns).

### 5.2 LiveView Security

#### 🟡 **CONCERN:** Socket Assigns Not Validated
```elixir
# lib/ash_phoenix_translations.ex:286-289
socket.assigns[:__translation_locale__] ||
  Map.get(socket.private.connect_params || %{}, "locale") ||
  Application.get_env(:ash_phoenix_translations, :default_locale, :en)
```

**Risk:** `connect_params` comes from client-side JavaScript:
```javascript
let liveSocket = new LiveSocket("/live", Socket, {
  params: {locale: userInput}  // ⚠️ Unsanitized user input
})
```

**Recommendation:**
```elixir
defp get_locale(%Phoenix.LiveView.Socket{} = socket) do
  locale = socket.assigns[:__translation_locale__] ||
           Map.get(socket.private.connect_params || %{}, "locale") ||
           Application.get_env(:ash_phoenix_translations, :default_locale, :en)

  # Validate locale
  case LocaleValidator.validate_locale(locale) do
    {:ok, valid_locale} -> valid_locale
    {:error, _} ->
      Logger.warning("Invalid locale in LiveView socket", locale: locale)
      Application.get_env(:ash_phoenix_translations, :default_locale, :en)
  end
end
```

### 5.3 CSRF Protection

✅ **NO ISSUES:** Library doesn't bypass CSRF. Relies on Phoenix's built-in protection.

---

## 6. File Operations Security (MEDIUM RISK 🟡)

### 6.1 CSV Import Path Traversal

**Files:**
- `lib/mix/tasks/ash_phoenix_translations.import.ex`
- `lib/mix/tasks/ash_phoenix_translations.export.ex`

#### 🟡 **CONCERN:** No Path Validation
```elixir
# Line 79
file_path = List.first(files)

# Line 124-125 (export)
if Code.ensure_loaded?(CSV) do
  file_path
  |> File.stream!()
  |> CSV.decode!(headers: true)
```

**Risk:** Path traversal if malicious paths provided:
```bash
mix ash_phoenix_translations.import ../../../../etc/passwd
```

#### Current Mitigation:
- Mix tasks typically run by developers/admins with filesystem access
- Not exposed to end users

#### Recommendation:
```elixir
defp validate_file_path(path) do
  abs_path = Path.expand(path)
  cwd = File.cwd!()

  # Ensure file is within project directory
  unless String.starts_with?(abs_path, cwd) do
    Mix.raise("File path must be within project directory")
  end

  # Ensure file exists
  unless File.exists?(abs_path) do
    Mix.raise("File not found: #{path}")
  end

  abs_path
end
```

### 6.2 File Upload Security (Export Operations)

#### 🟡 **CONCERN:** No File Size Limits
```elixir
# No limits on export size
records
|> Enum.map(fn record -> ... end)
|> CSV.encode()
|> Enum.into(File.stream!(output_path))
```

**Risk:** Large exports could exhaust memory/disk space.

**Recommendation:**
```elixir
config :ash_phoenix_translations,
  max_export_records: 10_000,
  max_export_size_mb: 100
```

---

## 7. Elixir-Specific Security Issues

### 7.1 ✅ No Code Injection
- No use of `Code.eval_string/1`
- No use of `:erlang.binary_to_term/1` on untrusted data

### 7.2 ✅ No Process Security Issues
- No dynamic process spawning based on user input
- GenServer (Cache) properly supervised

### 7.3 ✅ Binary Handling Safe
- All string operations use safe Elixir functions
- No manual binary parsing that could cause issues

### 7.4 🟡 Cache Security (Minor)

**File:** `lib/ash_phoenix_translations/cache.ex`

#### Potential Cache Poisoning
```elixir
# Lines 86-90
def put(key, value, ttl \\ nil) do
  ttl = ttl || @default_ttl
  expiry = DateTime.add(DateTime.utc_now(), ttl, :second)
  :ets.insert(@table_name, {key, value, expiry})
end
```

**Risk:** No validation on `value` - could cache malicious content if translation input is not validated elsewhere.

**Mitigation:** Validation should happen at the input layer (update_translation action), not in cache.

---

## 8. API Security (JSON:API & GraphQL)

### 8.1 JSON:API Locale Extraction

**File:** `lib/ash_phoenix_translations/json_api.ex`

#### 🔴 **CRITICAL:** Unsafe Atom Conversion (Already documented in Section 1)
```elixir
# Line 92
locale = conn.params["locale"] ->
  String.to_atom(locale)  # ❌ DANGEROUS
```

### 8.2 GraphQL Security

**File:** `lib/ash_phoenix_translations/graphql.ex`

#### ✅ **GOOD:** Locale Validation
```elixir
# Lines 310-316
defp validate_locale(locale) when is_binary(locale) do
  if locale =~ ~r/^[a-z]{2}(-[A-Z]{2})?$/ do  # ✅ Regex validation
    {:ok, String.to_atom(locale)}
  else
    :error
  end
end
```
**However:** Still converts to atom after regex check. Should use `String.to_existing_atom/1` instead.

**Recommendation:**
```elixir
defp validate_locale(locale) when is_binary(locale) do
  if locale =~ ~r/^[a-z]{2}(-[A-Z]{2})?$/ do
    try do
      {:ok, String.to_existing_atom(locale)}
    rescue
      ArgumentError -> :error
    end
  else
    :error
  end
end
```

---

## 9. Gettext Backend Security

**File:** Would use Gettext's .po file system

### ✅ **SAFE:** No Security Concerns
- Gettext compiles translations at build time
- No runtime file operations on user input
- No injection risks with standard Gettext usage

---

## 10. Testing Gaps

### 10.1 Missing Security Test Coverage

**Current Status:** Standard feature tests exist, but no dedicated security tests.

**Required Security Test Categories:**

1. **Atom Exhaustion Tests**
```elixir
test "rejects malicious locale atoms in CSV import" do
  csv = """
  resource_id,field,locale,value
  #{UUID.generate()},name,#{String.duplicate("a", 1000)},value
  """

  assert_raise Ash.Error.Invalid, fn ->
    ImportTranslations.parse_translations(csv, :csv)
  end
end
```

2. **XSS Prevention Tests**
```elixir
test "escapes malicious content in translation helpers" do
  product = %Product{
    name_translations: %{en: "<script>alert('xss')</script>"}
  }

  html = Helpers.t(product, :name)
  assert html_string(html) =~ "&lt;script&gt;"
  refute html_string(html) =~ "<script>"
end
```

3. **Authorization Tests**
```elixir
test "enforces translator locale restrictions" do
  translator = %{role: :translator, assigned_locales: [:es]}

  assert_raise Ash.Error.Forbidden, fn ->
    Product
    |> Ash.Changeset.for_update(:update_translation, %{
      attribute: :name,
      locale: :fr,  # Not in assigned_locales
      value: "Produit"
    }, actor: translator)
    |> Ash.update!()
  end
end
```

4. **Input Validation Tests**
```elixir
test "validates locale format in GraphQL" do
  invalid_locales = ["en-us", "english", "123", "<script>", "../../../../etc/passwd"]

  for locale <- invalid_locales do
    assert Graphql.validate_locale(locale) == :error
  end
end
```

---

## 12. Best Practices Compliance

### 12.1 ✅ OWASP Top 10 Compliance

| OWASP Risk | Status | Notes |
|------------|--------|-------|
| A01:2021 Broken Access Control | 🟡 | Policy checks implemented but need hardening |
| A02:2021 Cryptographic Failures | ✅ | No sensitive data storage issues |
| A03:2021 Injection | 🔴 | Atom exhaustion risk (CSV/API inputs) |
| A04:2021 Insecure Design | 🟡 | Some default-allow patterns |
| A05:2021 Security Misconfiguration | ✅ | Good defaults, room for improvement |
| A06:2021 Vulnerable Components | ✅ | Dependencies appear safe |
| A07:2021 Auth Failures | 🟡 | Policy implementation needs testing |
| A08:2021 Data Integrity | ✅ | Good use of Ecto/Ash validation |
| A09:2021 Logging Failures | 🟡 | Needs security event logging |
| A10:2021 SSRF | N/A | No external requests made |

### 12.2 Ash Framework Best Practices

✅ **GOOD:**
- Uses transformers correctly
- No wildcard `accept` lists
- Proper use of `Ash.Resource.Builder`
- Authorization hooks in place

🟡 **NEEDS IMPROVEMENT:**
- Add more comprehensive policy tests
- Document security assumptions
- Add audit logging for sensitive operations

---

## 13. Priority Action Items

### 🔴 CRITICAL (Fix Immediately)

1. **Replace ALL `String.to_atom/1` with validated conversion**
   - Files: 37 instances across CSV imports, API endpoints, Mix tasks
   - Estimated effort: 2-4 hours
   - Risk: High - DoS attack vector

2. **Add LocaleValidator module**
   - Whitelist-based validation
   - Integration with all input points
   - Estimated effort: 4 hours

### 🟡 HIGH (Fix Before Release)

3. **Harden Policy Checks**
   - Remove default-allow for unknown actions
   - Add actor validation
   - Validate custom policy modules
   - Estimated effort: 3 hours

4. **Add Security Test Suite**
   - Atom exhaustion tests
   - Authorization tests
   - XSS prevention tests
   - Estimated effort: 6 hours

5. **Fix XSS in HTML Helpers**
   - Escape all attribute values
   - Use Phoenix.HTML.Tag helpers
   - Estimated effort: 2 hours

### 🟢 MEDIUM (Address in Near Term)

6. **Add File Path Validation**
   - Validate Mix task file paths
   - Add size limits for exports
   - Estimated effort: 2 hours

7. **Add Security Documentation**
   - Security.md guide
   - Secure usage examples
   - Threat model documentation
   - Estimated effort: 3 hours

8. **Add Audit Logging**
   - Log policy decisions
   - Log rejected locales/fields
   - Log security events
   - Estimated effort: 2 hours

### 🟢 LOW (Enhancements)

9. **Add Rate Limiting Guidance**
   - Document rate limiting for API endpoints
   - Estimated effort: 1 hour

10. **Add Content Security Policy Support**
    - Helper for CSP headers
    - Estimated effort: 2 hours

---

## 14. Security Test Implementation Guide

### 14.1 Create Security Test Directory
```bash
mkdir -p test/security
```

### 14.2 Atom Exhaustion Test Suite
```elixir
# test/security/atom_exhaustion_test.exs
defmodule AshPhoenixTranslations.Security.AtomExhaustionTest do
  use ExUnit.Case

  describe "CSV import atom exhaustion prevention" do
    test "rejects unlimited unique locale atoms" do
      # Generate CSV with 1000 unique "locales"
      rows = for i <- 1..1000 do
        "#{UUID.generate()},name,locale_#{i},value_#{i}"
      end
      csv = "resource_id,field,locale,value\n" <> Enum.join(rows, "\n")

      assert_raise Ash.Error.Invalid.InvalidArgument, fn ->
        AshPhoenixTranslations.Changes.ImportTranslations.parse_translations(csv, :csv)
      end
    end

    test "rejects unlimited unique field atoms" do
      rows = for i <- 1..1000 do
        "#{UUID.generate()},field_#{i},en,value"
      end
      csv = "resource_id,field,locale,value\n" <> Enum.join(rows, "\n")

      assert_raise Ash.Error.Invalid.InvalidArgument, fn ->
        AshPhoenixTranslations.Changes.ImportTranslations.parse_translations(csv, :csv)
      end
    end
  end

  describe "API endpoint atom exhaustion prevention" do
    test "rejects malicious locale in JSON:API params" do
      conn = Phoenix.ConnTest.build_conn(:get, "/?locale=#{String.duplicate("x", 1000)}")

      # Should reject or sanitize, not create atom
      result = AshPhoenixTranslations.JsonApi.LocalePlug.call(conn, [])
      assert result.assigns[:locale] in [:en, :es, :fr] # Valid locales only
    end
  end
end
```

### 14.3 XSS Prevention Test Suite
```elixir
# test/security/xss_test.exs
defmodule AshPhoenixTranslations.Security.XSSTest do
  use ExUnit.Case
  import Phoenix.HTML

  setup do
    product = %TestProduct{
      name_translations: %{
        en: "<script>alert('xss')</script>",
        es: "<img src=x onerror='alert(1)'>",
        fr: "javascript:alert(1)"
      }
    }

    {:ok, product: product}
  end

  test "t/3 helper escapes HTML", %{product: product} do
    result = AshPhoenixTranslations.Helpers.t(product, :name, locale: :en)
    html_string = safe_to_string(result)

    assert html_string =~ "&lt;script&gt;"
    refute html_string =~ "<script>"
  end

  test "language_switcher escapes malicious class attribute" do
    opts = [class: "switcher\" onload=\"alert('xss')"]
    conn = build_conn(:get, "/")

    result = AshPhoenixTranslations.Helpers.language_switcher(conn, TestProduct, opts)
    html_string = safe_to_string(result)

    refute html_string =~ "onload="
  end
end
```

### 14.4 Authorization Test Suite
```elixir
# test/security/authorization_test.exs
defmodule AshPhoenixTranslations.Security.AuthorizationTest do
  use ExUnit.Case

  describe "policy enforcement" do
    test "denies translation edit without admin role" do
      user = %{id: 1, role: :user}
      product = create_product()

      assert_raise Ash.Error.Forbidden, fn ->
        product
        |> Ash.Changeset.for_update(:update_translation, %{
          attribute: :name,
          locale: :es,
          value: "Producto"
        }, actor: user)
        |> Ash.update!()
      end
    end

    test "translator can only edit assigned locales" do
      translator = %{id: 2, role: :translator, assigned_locales: [:es]}
      product = create_product()

      # Should succeed for assigned locale
      assert {:ok, _} =
        product
        |> Ash.Changeset.for_update(:update_translation, %{
          attribute: :name,
          locale: :es,
          value: "Producto"
        }, actor: translator)
        |> Ash.update()

      # Should fail for non-assigned locale
      assert_raise Ash.Error.Forbidden, fn ->
        product
        |> Ash.Changeset.for_update(:update_translation, %{
          attribute: :name,
          locale: :fr,
          value: "Produit"
        }, actor: translator)
        |> Ash.update!()
      end
    end
  end
end
```

---

## 15. Security Documentation Requirements

### 15.1 Create SECURITY.md
```markdown
# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |

## Reporting a Vulnerability

**Do not report security vulnerabilities through public GitHub issues.**

Please email security@example.com with:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

## Security Considerations

### Atom Exhaustion Prevention
This library accepts locale codes as input. Never use `String.to_atom/1`
on user input. Always validate against a whitelist:

```elixir
config :ash_phoenix_translations,
  supported_locales: [:en, :es, :fr]
```

### XSS Prevention
Use `t/3` helper for translations, not `raw_t/3` unless you control
the content source.

### Authorization
Always configure translation policies:

```elixir
translations do
  policy do
    view :authenticated
    edit :admin
  end
end
```

## Security Best Practices

1. Validate all locale input
2. Use compile-time locale atoms
3. Never bypass authorization
4. Escape user content in templates
5. Review custom policy modules
```

---

## 16. Compliance & Standards

### 16.1 CWE Coverage

| CWE ID | Issue | Status | Notes |
|--------|-------|--------|-------|
| CWE-79 | XSS | 🟡 | Partially mitigated, needs attribute escaping |
| CWE-89 | SQL Injection | ✅ | Not applicable, proper Ecto usage |
| CWE-94 | Code Injection | ✅ | Not applicable |
| CWE-400 | Resource Exhaustion | 🔴 | Atom exhaustion risk |
| CWE-284 | Access Control | 🟡 | Implemented, needs hardening |
| CWE-601 | Open Redirect | ✅ | Not applicable |
| CWE-611 | XXE | ✅ | Not applicable |

---

## 17. Conclusion

### Overall Security Assessment

The AshPhoenixTranslations library demonstrates **good security awareness** in its use of Ash Framework patterns, Ecto for database access, and Phoenix HTML escaping. However, it has **one critical vulnerability** (atom exhaustion) that must be addressed before production use.

### Key Strengths
✅ No SQL injection vulnerabilities
✅ Proper use of Ecto and Ash patterns
✅ Authorization framework in place
✅ Good documentation of XSS risks
✅ No code injection vectors

### Critical Gaps
🔴 Atom exhaustion via CSV imports and API endpoints
🟡 XSS risks in HTML helpers with unescaped attributes
🟡 Policy enforcement needs comprehensive testing
🟡 Missing security-focused test suite

### Release Recommendation

**Status:** 🔴 **NOT READY FOR PRODUCTION**

**Required Before Release:**
1. Fix all atom exhaustion vulnerabilities (37 instances)
2. Add LocaleValidator with whitelist validation
3. Harden policy checks
4. Add security test suite
5. Complete XSS mitigations

**Estimated Remediation Time:** 16-20 hours

### Post-Release Recommendations
- Implement audit logging
- Add security documentation
- Conduct penetration testing
- Set up automated security scanning
- Regular security reviews

---

## Appendix A: Vulnerability Reference

### A.1 All String.to_atom/1 Instances

Complete list with priority:

**🔴 CRITICAL (User Input)**
1. `lib/ash_phoenix_translations/changes/import_translations.ex:66` - CSV field
2. `lib/ash_phoenix_translations/changes/import_translations.ex:67` - CSV locale
3. `lib/mix/tasks/ash_phoenix_translations.import.ex:130` - CSV field
4. `lib/mix/tasks/ash_phoenix_translations.import.ex:131` - CSV locale
5. `lib/mix/tasks/ash_phoenix_translations.import.ex:148` - JSON field
6. `lib/mix/tasks/ash_phoenix_translations.import.ex:149` - JSON locale
7. `lib/ash_phoenix_translations/json_api.ex:92` - API param
8. `lib/ash_phoenix_translations/json_api.ex:123` - Accept-Language header
9. `lib/ash_phoenix_translations/json_api.ex:131` - Accept-Language header
10. `lib/ash_phoenix_translations/json_api.ex:179` - JSON key
11. `lib/ash_phoenix_translations/json_api.ex:192` - JSON locale
12. `lib/ash_phoenix_translations/graphql.ex:312` - GraphQL arg

**🟡 HIGH (Semi-Trusted)**
13-37. Export operations, validation tasks

---

## Appendix B: Code Examples

### B.1 Safe Locale Handling Pattern
```elixir
# Before (Unsafe)
def handle_locale(user_input) do
  String.to_atom(user_input)  # ❌
end

# After (Safe)
def handle_locale(user_input) do
  case LocaleValidator.validate_locale(user_input) do
    {:ok, locale} -> locale
    {:error, :invalid_locale} ->
      Logger.warning("Invalid locale rejected", input: user_input)
      :en
  end
end
```

### B.2 Safe HTML Generation Pattern
```elixir
# Before (Potential XSS)
HTML.raw("<div class=\"#{opts[:class]}\">#{content}</div>")  # ❌

# After (Safe)
Phoenix.HTML.Tag.content_tag(:div, content, class: opts[:class])  # ✅
```

---

**End of Security Audit Report**
