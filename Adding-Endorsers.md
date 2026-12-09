---
title: How to add a journal to the list of endorsers
---

# How to add a journal to the list of endorsers

The list of [Endorsers](Endorsers.md) is generated from a single data file, [`_data/endorsers.csv`]({{ site.github.repository_url }}/blob/development/_data/endorsers.csv). To add your journal, add a line to that file via a GitHub pull request.

## Before you start

- The endorsement should come from the editor responsible for the journal's reproducibility policy (typically the Data Editor).
- Make sure your journal considers that the template README contains all the elements it requires (see [Endorsers](Endorsers.md) for what endorsement means).
- You will need a (free) [GitHub account](https://github.com/signup).

## Steps

1. Open [`_data/endorsers.csv` in the GitHub editor]({{ site.github.repository_url }}/edit/development/_data/endorsers.csv). GitHub will offer to create a fork of the repository for you if you do not have write access.
2. Add one line at the end of the file, with the following columns:

   | Column        | Content                                                         | Required |
   |---------------|-----------------------------------------------------------------|----------|
   | `journal`     | Name of the journal (or publisher, for a family of journals)    | yes      |
   | `journal_url` | Link to the journal's home page                                 | no       |
   | `editor`      | Name of the endorsing editor                                    | yes      |
   | `role`        | Role of the endorsing editor, e.g., `Data Editor`               | yes      |
   | `role_url`    | Link to the journal's data editor guidance or policy page       | no       |
   | `date`        | Month and year of the endorsement, e.g., `January 2025`         | yes      |

   Leave optional columns empty, but keep the commas. If a value contains a comma, enclose it in double quotes. For example:

   ```
   Journal of Examples,https://example.org/journal,Jane Doe,Data Editor,https://example.org/data-policy,January 2025
   Another Journal,,John Smith,"Data Editor, Reproducibility",,February 2025
   ```

3. At the bottom of the page, select **Propose changes** (or **Commit changes**), briefly describe the endorsement, and then select **Create pull request**.

A maintainer will review the pull request. Once it is merged, the journal will appear on the [Endorsers](Endorsers.md) page after the next update of the website.

If you prefer not to use GitHub, contact the [Social Science Data Editors](https://social-science-data-editors.github.io/#contact).
