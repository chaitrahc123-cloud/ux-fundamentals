# Prototype Flow

## Eight views
1. Home (`01-home.svg`) — overview and upcoming tasks.
2. My Tasks (`02-my-tasks.svg`) — task list and filters.
3. Calendar (`03-calendar.svg`) — monthly calendar and schedule.
4. Profile (`04-profile.svg`) — account preferences.
5. Task Details (`05-task-details.svg`) — task description and checklist.
6. Add Task (`06-add-task.svg`) — task creation form.
7. Notifications (`07-notifications.svg`) — reminders and activity.
8. Search Results (`08-search-results.svg`) — filtered task list.

## Suggested Figma connections (8+)
1. Home → My Tasks: tap “View all tasks” (Navigate to).
2. Home → Add Task: tap “Quick add” (Open overlay/bottom sheet).
3. My Tasks → Task Details: tap a task card (Navigate to).
4. My Tasks → Add Task: tap “Add task” (Navigate to).
5. Task Details → My Tasks: tap “Mark as complete” (Navigate to).
6. Add Task → Task Details or My Tasks: tap “Save task” (Navigate to).
7. Home → Calendar: tap Calendar in bottom navigation (Navigate to).
8. Home → Profile: tap Profile in bottom navigation (Navigate to).
9. Home → Notifications: add a notification/bell icon and connect it (Navigate to).
10. Add Task → confirmation modal: tap “Save task” (Open overlay).
11. Quick add → bottom sheet: tap “Quick add” (Open overlay).

## Overlay specifications
- Confirmation modal: centered white card, 20px radius, dimmed scrim, close and Done actions.
- Quick-add bottom sheet: bottom aligned, rounded top corners, dimmed scrim, close and Save actions.
- Figma: use Open overlay; enable close when clicking outside where appropriate; use Smart Animate only for simple transitions.

## Interaction guidance
Use On click triggers. Prefer Navigate to for screen changes and Open overlay for modal/bottom-sheet behavior. Add a visible back/close action on overlay components.
