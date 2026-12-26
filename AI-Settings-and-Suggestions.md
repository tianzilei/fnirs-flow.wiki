Use a configured model to propose **Flow settings**, **participant column roles** or **changes to one MethodAtom**. For the [[local template exercise|Using-AI]], choose **Local template** and skip provider setup. An [[external assistant|AI-Agents]] uses its own connection.

> **Before importing settings**, keep a copy of the provider list you want to retain. Saving the imported file replaces the entire list on the server. Keep API keys outside the project, the repository and the dataset folder.

## Connect a model

The WebUI supports providers with an OpenAI-compatible Chat Completions endpoint. Click the **AI Settings** gear beside **AI Assist** in the top toolbar, then choose **Download template**. For a single provider, a minimal JSON file looks like this. Replace the example endpoint, model ID and key with the values for your service.

```json
{
  "providers": [
    {
      "id": "lab",
      "endpoint": "https://provider.example/v1",
      "api_key": "REPLACE_WITH_YOUR_KEY",
      "models": ["REPLACE_WITH_MODEL_ID"]
    }
  ]
}
```

The server saves the credentials in its provider file, by default `~/.config/fnirs-flow/providers.json`. Set `FNIRS_AI_CONFIG_PATH` before starting the server to choose a different file. The browser remembers the model selection.

![AI Settings with Choose JSON, Download template and the Model selector.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/ai-settings.png)

1. Select **Choose JSON** and check the provider, endpoint and model ID. If a model is already configured, you can select it directly under **Model**.
2. Check that the file includes every provider you need to retain. Choose **Save settings** or cancel the import.
3. Reopen **AI Settings** and choose **Test endpoint**. The test sends a short request without project data. Look for **Endpoint connected** and the intended model ID. Save your selection.

Use a public HTTPS endpoint. The server appends `/chat/completions` if needed. For a trusted model server on the same computer, start fnirs-flow with `FNIRS_AI_ALLOW_LOOPBACK=1` and use the literal address `127.0.0.1` or `[::1]` with the model server's port and API path. Selecting **Local template** calls no model, including a model running on your computer.

## Check what the provider will see

| WebUI action | Information sent to the model |
| --- | --- |
| **Generate draft** with a model selected | Scenario, data format, planned and modeled conditions, analysis intent, template operations and editable fields |
| **Suggest column mapping** | Allowed column headers and the grouping instructions you enter |
| **Suggest parameters** | Method, eligible parameter values and constraints, your instructions and any supplied sampling rate |

Check event labels, headers and free text for identifying details before you send a request. Keep raw recordings, participant names, machine paths and credentials out of the instructions. External agents have their own file and tool access.

## What actually saves a suggestion?

| Intended change | Preview or fill the form | Commit the change |
| --- | --- | --- |
| Flow draft | **Generate draft** and **Preview draft graph** | Review the settings, then **Apply reviewed draft → Confirm apply** |
| Participant roles | **Suggest column mapping** and **Use suggested mapping** | Check the fields, then **Import table** |
| One Atom | **Suggest parameters** and **Apply parameter changes** | Verify the edited node, then **Save** |

## Map a participant table

Suppose a table contains `subject_id` and `cohort`. Open **Data → Participants**, select the table and expand **AI-assisted metadata import**. Under **How should participants be grouped?**, try this instruction.

```prompt
Use subject_id to match participants to recordings and cohort
as the grouping column. Leave the outcome label empty. If a
role is ambiguous, ask me which header to use. Do not infer
group membership from an identifier.
```

Read the headers before enabling **Share column names and these instructions with the selected provider**. Select **Suggest column mapping**. The server withholds common sensitive headers and sends no participant rows. Check missing values and duplicate IDs locally.

![Example column mapping with subject_id as Participant ID, cohort as Group and Outcome label left unmapped.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/ai-mapping.png)

Verify the proposed fields. If the model returns several candidates, select the intended grouping column. Enter the **Reviewer** and select **Use suggested mapping**. This fills the import form. Review the fields again and select **Import table** to save the table.

## Check one MethodAtom

In **Flow**, select the filtering Atom and expand **AI parameter suggestions**. Enter the recording's **Measured sampling rate in Hz**. Use the rate from the acquisition metadata. Enter the rate before requesting advice so the single-Atom editor can check frequency limits.

```prompt
Check whether the current filter cutoffs are ordered correctly
and stay below half the measured sampling rate. Explain any
inconsistency. If a change depends on a study design detail
that I have not supplied, ask for it and keep the settings.
```

Select **Suggest parameters**. Compare each proposed value and unit with its current value. The server checks types, ranges and frequency limits. Read the explanation and any questions. If the proposal does not fit your protocol, leave the current values in place.

To accept changes, enter the **Reviewer** and select **Apply parameter changes**. This updates the editor. Select **Save** to persist the changes. For a previously approved AI draft, open **AI Assist → Review saved parameters** and repeat validation, review and application before compiling. This review uses the saved settings without another provider call. Reopen the saved Flow and [[check the compiled plan|Checks-and-Runs]] before running.

## Resolve common problems

| Symptom | Next check |
| --- | --- |
| **Test endpoint** is disabled | Save the imported provider list, then reopen **AI Settings**. |
| No mapping or parameter assistant appears | Check that **Model** names a configured provider model. For parameter advice, select an Atom with editable values. |
| `AI_PROVIDER_REQUEST_FAILED` | Check the saved model and endpoint. Open **AI Draft Review** and inspect the pending draft before trying again. A failed replacement can leave the previous candidate available. |
| `AI_DRAFT_STALE` | Reload the current draft and saved Flow. Review the new differences before applying or discarding anything. |

The [AI Assist contract](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_public_api.md#ai-assist) describes request fields, review records and provider limits. The [WebUI integration test](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/e2e/ai-assistance-real.spec.ts) uses a local test provider and synthetic participant data.
