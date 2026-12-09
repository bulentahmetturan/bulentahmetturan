# igpipe

igpipe is built to keep a steady flow of Instagram and Facebook posts coming into other projects. It is designed to run around the clock: a scheduler checks for new material every five minutes, while the system can also work through the account history that the platform makes available.

Each post is analyzed once. Video, audio, and images are processed into a record that can be sent to a project's own ingestion API. If that API is not ready, the record waits in a queue; when delivery resumes, igpipe sends items in order and records the receiving system's confirmation. This makes an interrupted run easier to resume without losing its place.
