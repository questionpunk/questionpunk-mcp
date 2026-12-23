# Tools

The 72 tools a signed-in connection to `https://app.questionpunk.com/api/v1` is offered. Generated from the live [server card](https://www.questionpunk.com/.well-known/mcp/server-card.json), version 1.2.0. After sign-in, the server's own `tools/list` is the final word.

**Permission** is what you approve on the consent screen. Some tools also need edit rights to the survey, and a few work only for its owner.

## Studies and questions

| Tool | What it does | Permission |
|---|---|---|
| `survey_create` | Create a new, empty draft survey. | `read`, `write` |
| `survey_get` | Read one survey: its questions, languages, screens and status. | `read` |
| `survey_list` | Find surveys. | `read` |
| `survey_update_title` | Rename a survey in one of its languages. | `read`, `write` |
| `survey_update_description` | Set or clear a survey's description in one of its languages. | `read`, `write` |
| `survey_duplicate` | Copy a survey, with its questions, logic and settings, into a new one. | `read`, `write` |
| `survey_check_custom_url` | Check whether a custom URL slug for the participant link is free. | `read` |
| `survey_update_welcome_screen` | Set or clear the welcome screen, in one of the survey's languages. | `read`, `write` |
| `survey_update_thank_screen` | Set or clear the thank-you screen, in one of the survey's languages. | `read`, `write` |
| `question_type_guide` | Read the settings a question type takes. | `read` |
| `question_create` | Add one question at a position in a survey. | `read`, `write` |
| `question_create_bulk` | Add several questions after the existing ones, in one call. | `read`, `write` |
| `question_update` | Change a question's settings, such as its answer type, scale range or whether it is required. | `read`, `write` |
| `question_update_text` | Rewrite a question's wording, answer options or scale labels in one language. | `read`, `write` |
| `question_delete` | Delete a question, and display logic that depends on its answers. | `read`, `write` |
| `question_reorder` | Move a question to a new position or between groups. | `read`, `write` |
| `template_list` | List every survey template, grouped by category. | `read` |
| `template_list_top_suggested` | List a short set of suggested templates. | `read` |
| `template_get` | Read one template's questions and settings. | `read` |
| `template_lookup` | Search survey templates by topic text or category. | `read` |
| `template_create_survey_from` | Create a draft survey, concept test or diary study from a template. | `read`, `write` |
| `survey_publish` | Publish a survey so its participant link takes responses. | `read`, `write` |
| `search` | Search the connected account's QuestionPunk studies by title or description. | `read` |
| `fetch` | Read one study by the id that `search` returned. | `read` |

## Display logic

| Tool | What it does | Permission |
|---|---|---|
| `display_logic_container_create` | Show a question only when a condition holds, e.g. ask a follow-up only to people who rated 6 or lower. | `read`, `write` |
| `display_logic_container_delete` | Remove all display logic from a question, so the question always shows. | `read`, `write` |
| `display_logic_group_create` | Add another group of conditions to a question's display logic. | `read`, `write` |
| `display_logic_group_update` | Change a display logic group's source question or URL parameter, or how it combines its rules. | `read`, `write` |
| `display_logic_group_delete` | Remove one group of a question's display logic with all its rules. | `read`, `write` |
| `display_logic_rule_create` | Add one condition to a display logic group. | `read`, `write` |
| `display_logic_rule_update` | Change one display logic rule's condition and arguments. | `read`, `write` |
| `display_logic_rule_delete` | Remove one condition from a display logic group. | `read`, `write` |
| `display_logic_rule_update_text` | Set the text a condition matches, in one of the survey's languages. | `read`, `write` |
| `display_logic_list` | List a survey's display logic. | `read` |

## Responses and reports

| Tool | What it does | Permission |
|---|---|---|
| `responses_list` | List a survey's responses, oldest first, 35 per page, with optional filters. | `read`, `responses:read` |
| `response_get_details` | Read every answer in one response. | `read`, `responses:read` |
| `responses_get_counts` | Count a survey's responses. Without filters it counts everything, including AI and flagged responses. | `read`, `responses:read` |
| `responses_wait` | Wait on the server, up to 12 seconds, until a survey has new responses. | `read`, `responses:read` |
| `responses_export` | Get private download links for a survey's responses, as CSV, Excel or SPSS. | `read`, `responses:read` |
| `report_get` | Read a survey's results: answer distributions and statistics for each question. Counts every response unless you filter. | `read`, `responses:read` |
| `report_get_crosstab` | Cross-tabulate two numeric questions of a survey. | `read`, `responses:read` |
| `report_load_more_answers` | Page through one question's open-text answers. | `read`, `responses:read` |
| `report_ai_analysis_history` | Read AI analyses already run in the QuestionPunk app for one question. | `read`, `responses:read` |
| `responses_read` | Read responses as JSON so your assistant can analyze, summarize or code them itself. | `read`, `responses:read` |
| `report_options_from_results` | Rank the top answers to a question, to reuse as another question's choices. | `read`, `responses:read` |

## Analysis skills

| Tool | What it does | Permission |
|---|---|---|
| `skill_list` | List the analysis skills the user can run. | `read` |
| `skill_prompt` | Get an analysis skill's prompt so your assistant can run it itself. | `read` |
| `skill_run` | Have QuestionPunk's AI run an analysis skill on a survey's responses and return the answer. Uses QuestionPunk credits. | `read`, `write`, `responses:read`, `ai` |
| `skill_run_get` | Read the answer of a skill run that returned status 'running'. | `read`, `responses:read` |
| `skill_create` | Save a reusable analysis prompt as a skill. | `read`, `write` |
| `skill_update` | Rename a saved skill, rewrite its prompt or change who it is shared with. | `read`, `write` |
| `skill_delete` | Delete a saved skill, for everyone it is shared with. | `read`, `write` |

## Website usability tests

| Tool | What it does | Permission |
|---|---|---|
| `usability_test_create_from_url` | Set up a usability test of a public website. Depending on the audience you choose, it also publishes the test for real people, starts an AI walkthrough that uses credits, or both. | `read`, `write`, `ai` |
| `usability_walkthrough_start` | Have AI personas try a usability test's tasks in a real browser. Uses QuestionPunk credits. | `read`, `write`, `ai` |
| `usability_test_findings_get` | Read a usability test's findings. | `read`, `write`, `responses:read` |

## AI personas and concept boards

| Tool | What it does | Permission |
|---|---|---|
| `synthetic_persona_list` | List your saved synthetic personas, newest first, up to 100, with their ids and details. | `read`, `responses:read` |
| `synthetic_persona_get` | Read one saved synthetic persona in full. | `read`, `responses:read` |
| `synthetic_run_list` | List a survey's synthetic (AI respondent) runs, newest 50, with their status. | `read`, `responses:read` |
| `synthetic_run_get` | Read one synthetic run's status and progress. | `read`, `responses:read` |
| `studio_use_edited_version` | Save a Studio board as a new revision of the production candidate or tested concept it was opened from. | `read`, `write` |

## Prolific

| Tool | What it does | Permission |
|---|---|---|
| `prolific_study_list` | List a survey's Prolific recruitment studies, newest first, with live status from Prolific, submissions, places taken, and reward and costs in dollars. | `read` |
| `prolific_study_get` | Get one Prolific study's live details by studyId. | `read` |
| `prolific_study_calc_cost` | Quote what a Prolific study would cost, without creating or charging anything. | `read` |
| `prolific_count_participants` | Count Prolific participants who match a set of screeners, to check a pool is big enough. | `read` |

## Notion

| Tool | What it does | Permission |
|---|---|---|
| `notion_status` | Whether this QuestionPunk account can sync to Notion, and its connected Notion workspaces. | `read` |
| `notion_list_databases` | Search the Notion databases shared with QuestionPunk. | `read` |
| `notion_list_pages` | Search the Notion pages shared with QuestionPunk, to choose where a new database goes. | `read` |
| `notion_survey_sync_get` | Read a survey's Notion sync. | `read` |
| `notion_survey_create_database` | Create a Notion database from a survey's questions and send its completed responses there, including earlier ones. | `read`, `write`, `responses:read` |
| `notion_survey_link_database` | Send a survey's completed responses, including earlier ones, to an existing Notion database. Replaces any database it synced to before. | `read`, `write`, `responses:read` |
| `notion_survey_sync_start` | Send completed responses that have no Notion page yet, or retry the ones that failed. | `read`, `write`, `responses:read` |

## Account

| Tool | What it does | Permission |
|---|---|---|
| `user_get` | Identify the connected QuestionPunk account. | `read` |
