# Modèle logique ou relationnel

_Le modèle conceptuel est retranscrit sous forme logique/relationnelle :_

person (pk_personne, name, definition, gender, death_date, nationality, fk_philosophical_doctrine)

publication (pk_publication, title, definition, date_of_publication, fk_person, fk_philosophical_doctrine)

philosophical_doctrine (pk_philosophical_doctrine, name, definition, appearance_period, fk_geographical_place)

education (pk_education, type, begin_date, end_date, fk_person, fk_organisation)

organisation (pk_organisation, name, definition, fk_geographical_place)

membership (pk_membership, begin_date, end_date, fk_person, fk_organisation)

embodiement (pk_embodiement, begin_date, end_date, fk_person, fk_organisation, fk_role)

role (pk_role, begin_date, end_date)

event (pk_event, name, begin_date, end_date, fk_person, fk_geographical_place, fk_events_type)

events_type (pk_events_type, name, definition)

persons_relationship (pk_persons_relationship, begin_date, end_date, fk_person, fk_persons_relationship_type)

persons_relationship_type (pk_persons_relationship_type, name, definition)

birth (pk_birth, date, fk_person, fk_geographical_place)

geographical_place (pk_geographical_place, longitude, latitude, fk_geographical_place_type)

geographical_place_type (pk_geographical_place_type, name, definition)