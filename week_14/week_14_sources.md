# Week 14 slide sources

Sources are separate from the spoken script. The final-project assignment controls project requirements; product documentation supports technical context.

## Slide 1: Week 14: project decisions and incident response

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 2: A small system you can explain

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 3: Platform paths

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 4: A project workload

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 5: Model and seed data

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 6: Model evidence

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 7: Four queries that answer real questions

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 8: Operational decisions

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 9: Logical recovery plan

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)
- https://www.mongodb.com/docs/atlas/backup-restore-cluster/
- https://www.mongodb.com/docs/database-tools/mongoexport/
- https://www.mongodb.com/docs/database-tools/mongodump/
- https://supabase.com/docs/guides/platform/backups

## Slide 10: One organized submission package

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 11: One focused demonstration

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 12: The 100-point rubric

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 13: Your next project task

- [Final Cloud Database Project](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/materials/assignments/final_project.md)

## Slide 14: Polyglot Incident Response

- CST4714 textbook, Chapter 14, and Notebook 08.

## Slide 15: An authoritative record and a projection

- CST4714 textbook, Chapter 14, sections on ownership and projections.

## Slide 16: Two separate writes have two outcomes

- CST4714 textbook, Chapter 14.
- https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html

## Slide 17: A timeout does not identify the stored outcome

- CST4714 textbook, Chapter 14, supplied incident and partial-failure explanation.

## Slide 18: Ticket identity, event identity, and version

- CST4714 textbook, Chapter 14, and Notebook 08 synthetic ticket fixture.

## Slide 19: The transactional outbox

- CST4714 textbook, Chapter 14.
- https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html

## Slide 20: Connect the notebook to your Atlas Free cluster

- CST4714 Notebook 08, Atlas transaction exercise.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/transactions/
- https://www.mongodb.com/docs/atlas/security/ip-access-list/
- https://www.mongodb.com/docs/atlas/driver-connection/

## Slide 21: An exception aborts the Atlas transaction

- CST4714 Notebook 08, Atlas transaction exercise.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/transactions/

## Slide 22: The ticket and its event commit together

- CST4714 Notebook 08, Atlas transaction exercise.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/transactions/

## Slide 23: Recorded events still need delivery

- CST4714 Notebook 08, Atlas transaction exercise.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/transactions/

## Slide 24: Idempotency and ordering are different properties

- CST4714 textbook, Chapter 14, and Notebook 08 delivery experiment.

## Slide 25: A version guard rejects stale deliveries

- CST4714 Notebook 08, real Atlas resident collection.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/update/
- https://www.mongodb.com/docs/manual/core/write-operations-atomicity/

## Slide 26: Predict the default Atlas delivery trace

- CST4714 Notebook 08, real Atlas resident collection.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/update/
- https://www.mongodb.com/docs/manual/core/write-operations-atomicity/

## Slide 27: Reordered delivery exposes the stale-write bug

- CST4714 Notebook 08, real Atlas resident collection.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/update/
- https://www.mongodb.com/docs/manual/core/write-operations-atomicity/

## Slide 28: Complete state and changes require different handling

- CST4714 textbook, Chapter 14, complete-state and delta-event comparison.

## Slide 29: MongoDB can compare and update atomically

- CST4714 Notebook 08, real Atlas resident collection.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/update/
- https://www.mongodb.com/docs/manual/core/write-operations-atomicity/

## Slide 30: Zero matches has several possible explanations

- CST4714 Notebook 08, real Atlas resident collection.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/update/
- https://www.mongodb.com/docs/manual/core/write-operations-atomicity/

## Slide 31: The architecture case follows one event

- CST4714 Week 14 lab, supplied incident record.

## Slide 32: Repair follows the authoritative direction

- CST4714 Week 14 lab and Chapter 14 incident response.

## Slide 33: Equal counts can conceal three different problems

- CST4714 Notebook 08, Atlas reconciliation and candidate collections.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/query/find/

## Slide 34: A separate candidate preserves the repair direction

- CST4714 Notebook 08, Atlas reconciliation and candidate collections.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/crud/query/find/

## Slide 35: Industry/Career Connection — Netflix

- https://netflixtechblog.com/dblog-a-generic-change-data-capture-framework-69351fb9099b

## Slide 36: Individual experiment: a delayed old event

- CST4714 Week 14 lab and Atlas Notebook 08, Cell 05.

## Slide 37: Lab submission: one incident update

- CST4714 Week 14 lab submission instructions.

## Slide 38: Final project operations clinic

- CST4714 final-project assignment and Week 14 project clinic.

## Slide 39: Access tests depend on the identity

- CST4714 textbook, Chapter 6, and final-project access requirement.
- https://supabase.com/docs/guides/database/postgres/row-level-security
- https://www.mongodb.com/docs/atlas/security-add-mongodb-users/

## Slide 40: An index decision begins with one query

- CST4714 textbook, Chapters 7 and 11, and final-project index requirement.
- https://www.postgresql.org/docs/current/using-explain.html
- https://www.mongodb.com/docs/manual/reference/explain-results/

## Slide 41: A restore test answers more than a backup command

- CST4714 textbook, Chapters 8 and 12, and final-project recovery requirement.
- https://www.postgresql.org/docs/current/app-pgdump.html
- https://www.mongodb.com/docs/database-tools/mongoexport/
- https://www.mongodb.com/docs/atlas/backup-restore-cluster/
- https://www.mongodb.com/docs/database-tools/mongodump/

## Slide 42: Two stores need an explicit recovery order

- CST4714 textbook, Chapter 14, recovery order and ownership.

## Slide 43: A demonstration another person can follow

- CST4714 final-project presentation requirement and Week 14 clinic.

## Slide 44: Individual clinic work

- CST4714 final-project assignment and Week 14 README.

## Slide 45: Explaining a database incident in an interview

- CST4714 textbook, Chapters 14 and 15, and Notebook 08.

## Slide 46: This week's videos

- CST4714 supplied Week 14 notebook, lab, and course materials.

## License

Original course prose is dedicated to the public domain under CC0 1.0. Source-specific notices control adapted material and external images.
