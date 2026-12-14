# SharePoint List Schema (`Automation_Discovery_Dossiers`)

Create a private SharePoint List accessible only to the automation engineering team. Power Automate writes rows using a service/flow connection so end-users do not need read access to other respondents' submissions.

## Columns

| Column Name | SharePoint Type | Notes |
| :--- | :--- | :--- |
| `Title` | Single line of text | Store `Submission_ID` (e.g., `<Project>_<UserEmail>_<UTC_Timestamp>`) |
| `Submitted_By_Name` | Single line of text | From Teams / Entra ID `User.DisplayName` |
| `Submitted_By_Email` | Single line of text | From Teams / Entra ID `User.Email` (used to track who hasn't completed yet) |
| `Project_Name` | Single line of text | Parsed from `dossier_json.project_name` |
| `Respondent_Role` | Single line of text | Parsed from `dossier_json.respondent_role` |
| `Experience_Level` | Choice | `new (<6m)`, `intermediate`, `tenured_sme` |
| `Est_Hours_Per_Week` | Number | Computed: `(cases_per_week * minutes_per_case) / 60` |
| `Unknown_Why_Count` | Number | Count of steps where `purpose_status == "unknown_needs_audit"` |
| `Has_Sensitive_Data` | Yes/No | `true` if `data_sensitivity_flags` is non-empty |
| `Recording_Link` | Hyperlink or Text | Parsed from `dossier_json.recording_or_sample.location_or_notes` |
| `Dossier_JSON` | Multiple lines of text (Plain) | Full validated `<dossier_json>` payload |
| `Submitted_At` | Date and Time | UTC submission timestamp |
