- release: the compiler-cache secret `shipit` tolerates in `[secrets]` with no
  requiring artifact is now `SCCACHE_R2_KEY`. The shared sccache bucket moved
  from Google Cloud Storage to Cloudflare R2, because CI runners sit outside
  Google Cloud and every cache read was billed as an internet download; R2
  charges nothing for downloads. `SCCACHE_R2_KEY` is base64 of the JSON object
  `{"access_key_id": ..., "secret_access_key": ...}`, the R2 S3 credential pair.
  The previous name is no longer tolerated: a `[secrets]` entry that still
  declares it is reported as an orphan, so rename the entry and its Doppler
  source.
