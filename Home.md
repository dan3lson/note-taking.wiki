Welcome to the shiny-winner wiki!

To-Dos

- Refresh last updated info on card after meeting action
- When going to meetings index page, if meeting exists, don't just skip creation, but also update attributes to reflect any new changes on the calendar front
- Begin/rescue "JSON::ParserError in MeetingsController#index -> A JSON text must at least contain two octets!" error
- Add note type cycle
- Add notes index page
- Fix date times for meetings
- Update note type icons underneath meeting subject as user deletes a note/note type via remote: true
- Update time_ago_in_words(note.updated_at)
- Complete tests

Quirks

- Hitting the back button is a no-no due to the single-page app nature/AJAX used for navigation