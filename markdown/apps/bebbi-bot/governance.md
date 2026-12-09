---
outline: deep
editLink: true
---

# Governance manager

The governance manager puts the rules for knowledge bases (Wissensspeicher) in Bebbi Bot into practice, as the DSFA "KI-Prototypen" requires them. Owners declare their knowledge bases and confirm them once a year, staff find shared knowledge bases in a directory, and the knowledge admin role has a request process.

It is a page inside Bebbi Bot, not a separate app, and users open it with their normal login. A daily job sends the reminders and the report to DCC and deletes old chats.

## Who does what

| Who | What they do |
|---|---|
| Owner of a knowledge base | Declares it once, then confirms it every year |
| Everyone signed in | Searches the directory and asks an owner for access |
| User who wants the knowledge admin role | Requests it and accepts the rights and duties, and gets the role right away |
| Knowledge admin | Finds the other knowledge admins, hands the role back when they no longer need it |
| DCC | Follows up on overdue and undeclared knowledge bases, confirms knowledge admins whose role came before the page, grants the role by hand where the automatic grant is off or fails |

The start page shows each user what is open for them: declarations, confirmations and the state of their role request.

## Declaration and yearly confirmation

Every knowledge base needs a declaration from its owner. The form asks for:

* purpose, contact and how to get access. The contact takes up to ten e-mail addresses of the canton or of Riehen (`…@bs.ch`, `…@riehen.ch` or a subdomain such as `…@dsb.bs.ch`)
* whether the knowledge base holds personal data, and if so the reference to the DSFA
* that the protection needs assessment (SWA) is done
* that the head of the Dienststelle approved it
* who may see it in the directory, and whether it is listed at all

A declaration is due again one year after the last confirmation. The owner then confirms that the knowledge base is still needed, that the documents were reviewed and that the sharing was reviewed. The owner can also change the declaration at that point.

An overdue confirmation has no automatic consequence. Nothing is unshared and no file is deleted. The owner gets reminders, DCC sees the knowledge base in its report and follows up.

## Directory and visibility

The directory lists the declared knowledge bases whose owners chose to list them, grouped by Departement and Dienststelle. "Zugang anfragen" opens a mail to the people who manage that knowledge base.

Visibility follows the canton's organisation. Each user belongs to an org unit, taken from their account at login: the Departement, then the Dienststelle and any levels below. The owner picks who sees an entry, from the whole canton down to their own unit. A user sees an entry if they belong to that unit.

A knowledge base with personal data may only serve one public organ (DSFA, ban on data pools). It can therefore be visible at most within a Dienststelle, and it needs a reference to the DSFA.

## Knowledge admin role

Knowledge admins may build and share their own assistants and skills (instructions the model loads on demand, for example a checklist) in Bebbi Bot. The role is membership in the Entra group `AP_PD-StatA_OpenWebUi-KnowledgeAdmin`. The request follows the DSFA:

```mermaid
graph LR
    A[User reads the duties<br/>and requests the role] --> B[Page adds the user<br/>to the Entra group]
    A --> C[User gets the rights<br/>and duties by mail]
    B --> D[Role is active<br/>after the next login]
```

The page adds the user to the group itself, so no one has to approve the request. It uses its own app registration, which may change the members of this group and nothing else, and it adds only the signed-in user. If that fails, for example because Entra does not answer, the request waits for DCC, who adds the user by hand. A user has one open request at a time.

Knowledge admins who had the role before the page existed confirm the rights and duties once on the same page. DCC asks them by mail, or records that they went through the steps before.

Knowledge admins see a list of the other knowledge admins, grouped by Departement and Dienststelle, so they find each other.

### Handing the role back

A knowledge admin who no longer needs the role hands it back on the role page ("Rolle abgeben"). This only works when they own no knowledge base: they delete their knowledge bases first, and the page links to them. The page then removes them from the Entra group. The role ends with their next login, and they can request it again later.

## Reminders and the report to DCC

| Mail | When |
|---|---|
| Reminder to the owner | When a declaration is missing, a confirmation is due within 30 days, or it is overdue. One mail lists all of the owner's knowledge bases that need attention, and it comes again every two weeks until they are done |
| Rights and duties | Once per role request, right away. If the mail relay does not take it, the daily job sends it |
| Confirmation for earlier knowledge admins | When DCC asks for it, right away or with the daily job |
| Report to DCC | At most once a week, when there is something to follow up: overdue or missing declarations, knowledge bases with personal data that are shared too widely, open role requests, knowledge admins who have not confirmed the duties |

Nothing is taken away or deleted because of a finding in the report. DCC follows up with the people concerned.

## Chat retention

Chats are deleted one year after their last use, together with the files uploaded in them. Two weeks before, the owner gets a mail that lists the chats and their deletion dates. Writing in a chat again starts the year over. No chat is deleted without that notice. Archiving a chat does not stop the deletion, so Bebbi Bot hides the archive button.

Knowledge base files are never deleted automatically. Their owners confirm every year that they are still needed.

## How it fits in

The governance manager keeps no copy of the knowledge bases. It reads them from Bebbi Bot directly, so a new knowledge base shows up as undeclared right away and a deleted one disappears. The declarations, role requests and an audit log of what happened are stored with Bebbi Bot's own data.

The page and its interface ship in the [custom image](/apps/bebbi-bot/image.md). The reminders, the report and the chat retention are steps of the [janitor](/apps/bebbi-bot/seeder-janitor.md#janitor).
