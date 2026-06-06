## Summary

This update adds full icon support across the rWEB application.

### Changes included:

- Backend:
  - Added optional `Icon` field to Goal model
  - Updated MongoDB schema handling

- Frontend:
  - Integrated emoji picker (emoji-mart)
  - Added PUT request to persist icon changes
  - Updated GoalManager to support icon selection and display

- Testing:
  - Added xUnit tests for GetGoalsForUser
  - Verified icon field is returned in API response

### Result:
- Icons persist after refresh
- End-to-end icon updates are fully functional
