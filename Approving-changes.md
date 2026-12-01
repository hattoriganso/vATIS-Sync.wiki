When the real-world D-ATIS changes the runways or approaches of an ATIS you have connected, vATIS-Sync will notify you and wait for your approval before syncing. Other changes are synced automatically. When a runway change is waiting, a notification will appear in the corner of the screen:

<img width="543" alt="The review notification" src="https://github.com/user-attachments/assets/7fd09683-ffde-4ceb-9aeb-9880ae2910e9" />

This notification won't take keyboard focus. Press **Review** when you're ready, or **Later** to hide it for 3 minutes (by default). Until you answer, nothing is written to that airport's stations. The rest of your airports keep syncing.

When more than one airport is waiting, the notification shows how many, and **Review** starts with the one that has
waited longest.

## Review the changes

Pressing **Review** opens a window showing the changes waiting to be applied. The words that differ are highlighted.

Your answer covers every station of the airport, so the window lists each one whose text would change. Here only
KMIA_D changes runways, and KMIA_A is listed because its text changes too:

<img width="957" alt="The review window for an airport with two stations" src="https://github.com/user-attachments/assets/be66aba8-954c-4cde-b7ae-5992413ae02b" />

## Choose

| Option | Effect |
|---|---|
| **Apply** | vATIS-Sync writes the new text into vATIS and resumes syncing the airport. |
| **Disregard** | vATIS keeps the current text. You're asked again only if the real-world D-ATIS changes again. |
| **Disregard *airport* for this session** | vATIS keeps the current text, and you aren't asked about that airport again until you stop and restart the sync. |

Pressing Esc or closing the window counts as **Disregard**.

## After you disregard

The airport reads **Disregarded** in amber, as a reminder that vATIS differs from the real-world D-ATIS. It clears
when the two agree again, when you apply a later change, or when you stop the sync.

To catch up with the real-world D-ATIS, open the airport's page and press **Resync**. If the change still needs
approval, the notification comes back and you choose again.

<img width="1182" alt="A Disregarded airport with the Resync banner" src="https://github.com/user-attachments/assets/f0c5a490-391b-4b34-b7c3-b273aea8883d" />

## In case you miss the notification

- The airport reads **Needs review** in amber in the left column, and its page has a **Review** button.

- The tray menu has **Review waiting changes**.
[text](url)
<img width="1182" alt="An airport that needs review" src="https://github.com/user-attachments/assets/ce3acbcc-9b5a-4f42-8dad-ce46181577c7" />

