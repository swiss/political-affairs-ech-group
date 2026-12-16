# operations

Meeting Schema for various legislative bodies


URI: https://ch.paf.link/schema/operations

Name: operations



## Classes

| Class | Description |
| --- | --- |
| [AgendaItem](AgendaItem.md) | An agenda item of a meeting as planned beforehand |
| [AgendaItemReference](AgendaItemReference.md) | Lightweight reference to an agenda item (eCH-0293 AgendaItem or ProtocolItem)... |
| [Attendance](Attendance.md) | Aggregated attendance record for a meeting (number of members present, absent... |
| [Container](Container.md) | Container for the records of public council operations: legislatures, session... |
| [Election](Election.md) | An election in which a parliamentary body appoints one or several persons to ... |
| [Expression](Expression.md) | FRBR Expression: a concrete language version of a Work |
| [GroupReference](GroupReference.md) | Lightweight reference to a group with key identification data at time of link... |
| [HasCreationModificationDates](HasCreationModificationDates.md) | A mixin class that provides slots for modeling creation and modification date... |
| [HasIdentification](HasIdentification.md) | A mixin class that provides slots for the identification of an entity |
| [HasReferenceIdentification](HasReferenceIdentification.md) | A mixin class that provides the slots with which a reference names the entity... |
| [HasTemporalValidity](HasTemporalValidity.md) | A mixin class that provides slots for modeling a temporal validity of informa... |
| [IndividualAttendance](IndividualAttendance.md) | Individual attendance record for a specific person at a meeting (linked via t... |
| [IndividualVote](IndividualVote.md) | The vote cast by an individual member in a voting |
| [IsAgendaItem](IsAgendaItem.md) | A mixin class that provides the elements of an agenda item: designation, type... |
| [IsEventReference](IsEventReference.md) | A mixin class for lightweight references to an event of parliamentary operati... |
| [IsEventWithDuration](IsEventWithDuration.md) | A mixin class that provides slots for modeling events or occurrences with tim... |
| [IsInstantaneousEvent](IsInstantaneousEvent.md) | A mixin class that provides slots for modeling instantaneous events or occurr... |
| [IsProcessStep](IsProcessStep.md) | A mixin class for a single step in a multi-stage process (e |
| [JointDebate](JointDebate.md) | A joint debate: several agenda items are deliberated together, for instance s... |
| [Legislature](Legislature.md) | Term of office of a parliament as a legislative assembly |
| [Manifestation](Manifestation.md) | FRBR Manifestation: a concrete file format of an Expression, addressable via ... |
| [Media](Media.md) | Media files or documents (including protocols in PDF/HTML/WORD or links to au... |
| [Meeting](Meeting.md) | The individual sitting of a body — the level at which agenda items are delibe... |
| [MeetingReference](MeetingReference.md) | Lightweight reference to a meeting (eCH-0293 Meeting) with its label and date... |
| [Motion](Motion.md) | A formal proposal submitted during the proceedings, such as an amendment to a... |
| [MultilingualString](MultilingualString.md) | A string that can contain text in multiple languages |
| [MultilingualUri](MultilingualUri.md) | A URI together with the language of the resource it points to |
| [MultilingualValue](MultilingualValue.md) | A multilingual string with language specification |
| [PersonReference](PersonReference.md) | Lightweight reference to a person with key identification data at time of lin... |
| [Protocol](Protocol.md) | The minutes of a meeting, recorded after the meeting and kept exactly once pe... |
| [ProtocolItem](ProtocolItem.md) | An agenda item as actually recorded in the protocol |
| [Resolution](Resolution.md) | The formal decision taken on an agenda item, including the voting procedures ... |
| [Session](Session.md) | A session: a contiguous period of sittings within a legislature |
| [Speech](Speech.md) | A speech or statement made during a meeting (also called Votum or speaker seg... |
| [SpeechReference](SpeechReference.md) | Lightweight reference to a speech (eCH-0293 Speech) with its label and date a... |
| [TextSegment](TextSegment.md) | A text segment such as cross-references or subtitles |
| [TotalOther](TotalOther.md) | Vote count for one option of a multiple-choice voting |
| [Voting](Voting.md) | A voting on a substantive question: the subject (question), the procedure, th... |
| [VotingReference](VotingReference.md) | Lightweight reference to a voting (eCH-0293 Voting) with its label and date a... |
| [Work](Work.md) | FRBR Work: the abstract document as such, independent of a concrete language ... |
| [WorkContainer](WorkContainer.md) | Container for the documents (FRBR Works) of this schema |



## Slots

| Slot | Description |
| --- | --- |
| [abbreviation](abbreviation.md) | Abbreviation (can be multilingual) |
| [actor_fullname](actor_fullname.md) | Full name of the actor/person |
| [actor_name](actor_name.md) | Name of the political body in plain text (e |
| [administrative_id](administrative_id.md) | Administrative ID of the legislative body, such as a municipality, canton, or... |
| [affair_id](affair_id.md) | Identifier of the affair (eCH-0295) the record refers to |
| [agenda_item_category](agenda_item_category.md) | Free categorisation of the agenda item by content or grouping, e |
| [agenda_item_description](agenda_item_description.md) | Subtitle or detailed description of the agenda item |
| [agenda_item_ids](agenda_item_ids.md) | The agenda items associated with the voting |
| [agenda_item_number](agenda_item_number.md) | Number of the agenda item on the agenda, e |
| [agenda_item_position](agenda_item_position.md) | Integer position of the agenda item in the meeting sequence, used for sorting... |
| [agenda_item_reference](agenda_item_reference.md) | Reference to an agenda item (eCH-0293), with its label and date and time at t... |
| [agenda_item_title](agenda_item_title.md) | Title of the agenda item |
| [agenda_item_type](agenda_item_type.md) | Type of agenda item, distinguishing individual items from groups |
| [agenda_items](agenda_items.md) | Agenda items planned for this meeting or session, embedded as a list |
| [attendance_type](attendance_type.md) | Type of individual attendance |
| [attendances](attendances.md) | Collection of attendance records |
| [category](category.md) | Category of the element |
| [count](count.md) | The count of votes for the total other category |
| [date_actual](date_actual.md) | The actual date of an instantaneous event or occurrence (without time duratio... |
| [date_begin_actual](date_begin_actual.md) | The actual start date of an event or occurrence with time duration |
| [date_begin_planned](date_begin_planned.md) | The planned start date of an event or occurrence with time duration |
| [date_created](date_created.md) | The date when an entity was created |
| [date_end_actual](date_end_actual.md) | The actual end date of an event or occurrence with time duration |
| [date_end_planned](date_end_planned.md) | The planned end date of an event or occurrence with time duration |
| [date_modified](date_modified.md) | The date when an entity was last modified |
| [date_planned](date_planned.md) | The planned date of an instantaneous event or occurrence (without time durati... |
| [datetime_actual](datetime_actual.md) | The actual date and time of an instantaneous event or occurrence (without tim... |
| [datetime_begin](datetime_begin.md) | The date and time when the meeting or voting begins |
| [datetime_begin_actual](datetime_begin_actual.md) | The actual start date and time of an event or occurrence with time duration |
| [datetime_begin_planned](datetime_begin_planned.md) | The planned start date and time of an event or occurrence with time duration |
| [datetime_created](datetime_created.md) | The date and time when an entity was created |
| [datetime_end](datetime_end.md) | The date and time when the meeting or voting ends |
| [datetime_end_actual](datetime_end_actual.md) | The actual end date and time of an event or occurrence with time duration |
| [datetime_end_planned](datetime_end_planned.md) | The planned end date and time of an event or occurrence with time duration |
| [datetime_modified](datetime_modified.md) | The date and time when an entity was last modified |
| [datetime_planned](datetime_planned.md) | The planned date and time of an instantaneous event or occurrence (without ti... |
| [description](description.md) | Descriptive text of the element |
| [document_category](document_category.md) | Category of the document |
| [documents](documents.md) | List of documents (FRBR Works) linked to the entity |
| [election_type](election_type.md) | Type of election procedure |
| [elections](elections.md) | Collection of election records |
| [expression_description](expression_description.md) | Descriptive text of the language version |
| [expression_language](expression_language.md) | Language code in ISO 639-1 format |
| [expression_title](expression_title.md) | Title of the language version |
| [expressions](expressions.md) | The language versions (Expressions) of a Work |
| [format](format.md) | The file format of the manifestation (e |
| [global_uri](global_uri.md) | A unique, globally valid URI for the entity |
| [group_id](group_id.md) | Reference to the group or body (lightweight snapshot at time of linking) |
| [group_label](group_label.md) | Name of the body/group at time of linking |
| [group_name](group_name.md) | Name of the group or body in plain text, in addition to the reference `group_... |
| [group_reference](group_reference.md) | Reference to a group or body according to eCH-0294 with snapshot data at time... |
| [has_protocol](has_protocol.md) | Reference to the protocol (minutes) of this meeting, recorded after the meeti... |
| [has_resolution](has_resolution.md) | The formal decision taken on this agenda item, e |
| [individual_attendances](individual_attendances.md) | Collection of individual attendance records |
| [individual_vote_type](individual_vote_type.md) | Type of vote cast (yes, no, abstention, no vote, etc |
| [individual_votes](individual_votes.md) | Collection of individual vote records |
| [is_active](is_active.md) | Indicates whether the information is currently valid |
| [joint_agenda_item_ids](joint_agenda_item_ids.md) | Identifiers of the agenda items (AgendaItem or ProtocolItem) debated jointly |
| [joint_debates](joint_debates.md) | Joint debates attached to this record: on an agenda item, the debates in whic... |
| [label](label.md) | Assign a label to a structured piece of information (e |
| [label_abstention](label_abstention.md) | Meaning of an 'abstention' vote |
| [label_long](label_long.md) | Assign an extended label to a structured piece of information (e |
| [label_no](label_no.md) | Meaning of a 'no' vote |
| [label_yes](label_yes.md) | Meaning of a 'yes' vote |
| [landing_page](landing_page.md) | URL providing further information |
| [language](language.md) | Language code in ISO 639-1 format (two lowercase letters, e |
| [leading_actor_id](leading_actor_id.md) | The leading department for the agenda item |
| [legislatures](legislatures.md) | Collection of legislature records |
| [local_id](local_id.md) | Local identifier |
| [location](location.md) | Place where the meeting is held — the physical room ("Federal Palace, Nationa... |
| [majority_count](majority_count.md) | Number of votes required for the relevant majority threshold |
| [majority_type](majority_type.md) | Type of majority required for the vote (absolute, two-thirds, etc |
| [manifestation_url](manifestation_url.md) | URL under which the file form can be retrieved |
| [manifestations](manifestations.md) | The file forms (Manifestations) of an Expression |
| [media_format](media_format.md) | MIME type of the media file |
| [media_type](media_type.md) | Type of media (audio, video, document) |
| [media_url](media_url.md) | URL to media file (audio/video) |
| [meeting_abbreviation](meeting_abbreviation.md) | Short designation of the session or meeting (e |
| [meeting_reference](meeting_reference.md) | Reference to a meeting (eCH-0293), with its label and date and time at time o... |
| [meetings](meetings.md) | Collection of meeting records |
| [multilingual_value](multilingual_value.md) | A multilingual value with language specification |
| [name](name.md) | Multilingual full designation |
| [number](number.md) | Number of the session or meeting as designated by the body, e |
| [optional](optional.md) | Indicates if the meeting or voting is optional |
| [parent_agenda_item](parent_agenda_item.md) | Identifier of the agenda item this record belongs to |
| [parent_attendance](parent_attendance.md) | The Attendance aggregate this individual attendance record belongs to |
| [parent_legislature](parent_legislature.md) | Identifier of the legislature to which the session or meeting belongs |
| [parent_meeting](parent_meeting.md) | Identifier of the meeting this record belongs to |
| [parent_protocol](parent_protocol.md) | The protocol in which the voting or election is recorded |
| [parent_protocol_item](parent_protocol_item.md) | The recorded agenda item (ProtocolItem) under which the voting or election to... |
| [parent_session](parent_session.md) | Identifier of the session to which the meeting belongs |
| [parent_type](parent_type.md) | Type of parent object (meeting, agenda, speech, affair) |
| [parent_voting](parent_voting.md) | The ID of the voting associated with the individual vote |
| [person_reference](person_reference.md) | Reference to a person according to eCH-0294 with snapshot data at time of lin... |
| [position](position.md) | Integer position within the superordinate sequence, e |
| [protocol_items](protocol_items.md) | Agenda items as actually recorded in the protocol |
| [protocols](protocols.md) | Collection of protocol records |
| [reason](reason.md) | Reason for absence, lateness or substitution (free-text, multilingual) |
| [remark](remark.md) | Free-text remark or note for edge cases or additional context on a process st... |
| [resolution_type](resolution_type.md) | Type of resolution taken on the agenda item |
| [resolutions](resolutions.md) | Collection of resolution records |
| [result](result.md) | Result of the procedure |
| [result_text](result_text.md) | Free text describing the outcome, e |
| [role](role.md) | Role of the person (e |
| [seat_nr](seat_nr.md) | The seat number of the individual vote, if applicable |
| [sequential_number](sequential_number.md) | Sequential number of the session or meeting as an integer, used for ordering |
| [sessions](sessions.md) | Collection of session records |
| [spatial](spatial.md) | Spatial reference to a LINDAS resource (fos-municipality number, fos-canton n... |
| [speaking_actor_id](speaking_actor_id.md) | The speaker or head of the department for the agenda item |
| [speech_reference](speech_reference.md) | Reference to a speech (eCH-0293), with its label and date and time at time of... |
| [speeches](speeches.md) | Collection of speech records |
| [start](start.md) | Start indicator or position |
| [state](state.md) | Whether the meeting takes place as planned at all (planned, canceled, postpon... |
| [state_id](state_id.md) | State identifier of the agenda item (reference to a state enumeration or a cu... |
| [state_name](state_name.md) | Diverging, free-text status designation, where the status enumeration does no... |
| [status](status.md) | Free status designation, used where the state enumeration does not apply |
| [text](text.md) | Text content of the element |
| [text_format](text_format.md) | Format of text (text, html, html_with_timestamps) |
| [text_segments](text_segments.md) | Collection of text segments (e |
| [text_type](text_type.md) | Type of text (raw draft, edited version) |
| [tie_breaker](tie_breaker.md) | Indicates whether the result was decided by the casting vote of the presiding... |
| [title](title.md) | Title of the element |
| [total](total.md) | Total number of votes, excluding absent and president's vote |
| [total_absent](total_absent.md) | Number of absent members who could not take part |
| [total_count](total_count.md) | Total number of members of the body (reference value for quorum calculations) |
| [total_count_abstention](total_count_abstention.md) | Total number of abstentions |
| [total_count_no](total_count_no.md) | Total number of 'no' votes |
| [total_count_yes](total_count_yes.md) | Total number of 'yes' votes |
| [total_excused](total_excused.md) | Total number of excused absences |
| [total_other](total_other.md) | Vote counts for the options of a multiple-choice voting, one entry per option... |
| [total_present](total_present.md) | Total number of members present |
| [type](type.md) | Generic type designation |
| [type_label](type_label.md) | Custom type label when standard type values don't apply |
| [url](url.md) | Landing page or further web address, multilingual |
| [valid_from](valid_from.md) | The date from which the information is valid |
| [valid_through](valid_through.md) | The date until which the information is valid, inclusive |
| [value](value.md) | The value of an information besides other attributes such as type, language, ... |
| [version](version.md) | Version number or identifier |
| [vote_procedures](vote_procedures.md) | Procedures by which the vote was taken |
| [voting_reference](voting_reference.md) | Reference to a voting (eCH-0293), with its label and date and time at time of... |
| [voting_title](voting_title.md) | Title or question being voted on |
| [voting_type](voting_type.md) | Type of voting procedure (preliminary, final, secret, etc |
| [votings](votings.md) | Collection of voting records |
| [weight](weight.md) | Voting weight of the member; normally 1 |
| [wikidata_uri](wikidata_uri.md) | A URI that refers to a Wikidata entity, e |
| [works](works.md) | The documents (FRBR Works) contained in the container |


## Enumerations

| Enumeration | Description |
| --- | --- |
| [AgendaItemTypeEnum](AgendaItemTypeEnum.md) | Type of agenda item, distinguishing individual items from grouped items |
| [AttendanceTypeEnum](AttendanceTypeEnum.md) | Type of individual attendance |
| [DocumentCategoryEnum](DocumentCategoryEnum.md) | Categories for classifying documents referenced in eCH standards 0292-0297 |
| [ElectionTypeEnum](ElectionTypeEnum.md) | Type of election procedure |
| [IndividualVoteTypeEnum](IndividualVoteTypeEnum.md) | Type of individual vote cast by a member |
| [MajorityTypeEnum](MajorityTypeEnum.md) | Type of majority required for the vote |
| [ResolutionTypeEnum](ResolutionTypeEnum.md) | Type of resolution taken on an agenda item |
| [StateEnum](StateEnum.md) | State of the meeting |
| [VotingTypeEnum](VotingTypeEnum.md) | Type of voting procedure |


## Types

| Type | Description |
| --- | --- |
| [Boolean](Boolean.md) | A binary (true or false) value |
| [Curie](Curie.md) | a compact URI |
| [Date](Date.md) | a date (year, month and day) in an idealized calendar |
| [DateOrDatetime](DateOrDatetime.md) | Either a date or a datetime |
| [Datetime](Datetime.md) | The combination of a date and time |
| [Decimal](Decimal.md) | A real number with arbitrary precision that conforms to the xsd:decimal speci... |
| [Double](Double.md) | A real number that conforms to the xsd:double specification |
| [Float](Float.md) | A real number that conforms to the xsd:float specification |
| [Integer](Integer.md) | An integer |
| [Jsonpath](Jsonpath.md) | A string encoding a JSON Path |
| [Jsonpointer](Jsonpointer.md) | A string encoding a JSON Pointer |
| [Ncname](Ncname.md) | Prefix part of CURIE |
| [Nodeidentifier](Nodeidentifier.md) | A URI, CURIE or BNODE that represents a node in a model |
| [Objectidentifier](Objectidentifier.md) | A URI or CURIE that represents an object in the model |
| [Sparqlpath](Sparqlpath.md) | A string encoding a SPARQL Property Path |
| [String](String.md) | A character string |
| [Time](Time.md) | A time object represents a (local) time of day, independent of any particular... |
| [Uri](Uri.md) | a complete URI |
| [Uriorcurie](Uriorcurie.md) | a URI or a CURIE |


## Subsets

| Subset | Description |
| --- | --- |
