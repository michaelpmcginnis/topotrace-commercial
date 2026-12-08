# Operations and user walkthroughs

## Local verification

Run `go test ./...`, start `go run ./cmd/topotrace`, then verify the dashboard and representative `/api/*` endpoints.

## Fleet workflow

Enroll or run an agent, wait for its snapshot to cook, review the host posture and changes, then triage findings through the work queue. Any remediation must use an allow-listed action and leave an audit entry.
