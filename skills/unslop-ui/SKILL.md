---
name: unslop-ui
description: Review or simplify an existing screen, component, or flow that feels AI-generated, generic, cluttered, or overdesigned. Use for requests to unslop an interface, cut UI filler, or remove unnecessary decoration and interaction steps. Skip prose-only edits and general visual polish.
license: MIT
---

# Unslop UI

Start with a task someone does on this screen. What do they need to find, decide, and do? Give priority to the facts that change their decision and the action that follows. Keep the product's visual identity, density, and established components.

Inspect the rendered screen and try the interaction when possible. For a critique, recommend specific changes without editing. For a fix, make the smallest coherent change in the components responsible. Preserve data contracts and what each action does. With only a screenshot, separate what you can see from behavior you need to verify. A tiny "View" link alone tells you nothing about whether the rest of the row responds.

## Ten checks

Use only the checks that help with the task.

1. **Remove decorative stripes.** If swapping the colored left borders between two orders changes nothing about how someone reads them, drop the stripes. Align names, dates, and amounts so people can scan down the list. Preserve meaningful selection, focus, and warning cues.

2. **Cut narration.** Cover the help text. If the field label and current value already tell someone how to choose an account, remove the sentence explaining the dropdown. Keep labels, unfamiliar constraints, consequences, and recovery instructions. A warning like "Printing labels sends a dispatch email to each customer" can change someone's decision.

3. **Avoid stacking dialogs.** Let people search for and add guests inside the event form. For a longer detour, change steps within the same dialog and provide a way back. Keep the draft and necessary confirmations. Escape should dismiss an open suggestion list before it closes the form. Restore focus when the dialog closes.

4. **Name the thing and the action.** Use the words people look for. A heading like "Your creative hub" can become "Print runs". If the button prints labels, call it "Print labels". Make sure the label matches the actual effect, especially for irreversible actions.

5. **Take a second pass.** After trimming the words, hide whole blocks in turn. Can someone find a booking faster without the greeting, summary tiles, or repeated activity history? Keep the guest, dates, and room. Try a busy list before treating filters as clutter. Preserve every supported task.

6. **Save emphasis for exceptions.** Put routine status in plain text. One "On hold" badge should stand out among ready jobs. When comparing statuses is the task, keep a consistent column. Never rely on color alone.

7. **Hold the target still.** Reserve space for late content. Set the image's aspect ratio before it arrives so the button below it stays under the pointer. Check a narrow viewport and longer labels. Let text wrap instead of clipping it to hold a fixed height.

8. **Match the target to the row.** For a single destination, make the row one full-width link with visible focus. Use a button for an action. If the row also has a checkbox or menu, give the primary target the remaining space. Keep controls independent. Avoid nested controls, duplicate tab stops, and click handlers on inert containers.

9. **Study a familiar flow.** Compare equivalent tasks on another working screen in the product or in apps you can inspect. Look for where people need a fact to make a decision. For example, putting the total directly above "Place order" lets buyers check the amount as they confirm. Name only examples you actually examined.

10. **Use one matching skeleton.** For a slow inbox, align the avatar, text, and timestamp placeholders with the final rows. Skip the sequence of generic cards, text bars, then rows. Keep existing content visible during refresh when useful. Leave instant interactions alone.

## Check the result

For edits, compare the same task and data before and after, including an ordinary case and an exception. Exercise changed controls with keyboard and pointer. For a list with batch actions, try selecting one row, opening another, and filtering the first out of view. Can you still tell which items the action will affect? For loading changes, delay the response and inspect the transition to content, empty, and error states. Try the affected layout at a narrow width.

Lead with the most consequential finding or change. Point to the element, explain what the user gains, and give exact replacement copy where useful. Say what you verified and what remains uncertain. If nothing would improve the task, leave the UI alone and say why.
