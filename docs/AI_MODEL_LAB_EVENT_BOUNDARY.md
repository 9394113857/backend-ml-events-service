# AI Model Lab — Events Service Boundary

**Status:** Future integration note only. No event schema, endpoint or database changes are made.

The first AI Model Lab milestone does not require the ML Events Service. Project ownership, upload authorization, training status and cleanup must be enforced by the service that owns the ML Lab workflow, not inferred from analytics events.

If operational events are introduced later, consider minimal events such as:
- ml_lab_project_created
- ml_lab_upload_completed
- ml_lab_training_started
- ml_lab_training_completed
- ml_lab_training_failed
- ml_lab_cleanup_completed
- ml_lab_cleanup_failed

Security and privacy:
- Derive user identity from verified authentication, not a client-supplied user ID.
- Do not send image bytes, image filenames, private storage URLs, tokens or model binaries to analytics.
- Keep telemetry optional and avoid making successful cleanup dependent on analytics availability.
- Define retention and consent expectations before collecting user-level activity.
- Do not treat an analytics event as proof that a resource was actually deleted.
