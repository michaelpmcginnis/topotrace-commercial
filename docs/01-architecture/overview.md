# System overview

TopoTrace agents send bounded snapshots to the ingest daemon. The platform cook pipeline normalizes those files into a shared store interface backed by memory/JSON or Postgres. The REST API, evaluator, and embedded dependency-free UI consume the same model.
