## Summary
- Closes #<issue-number>
- Chunk Plan: `plans/<chunk>.md`

## MAGI + GitHub Flow Verification
- [ ] `python3 check_magi1.py` passes (0 claim collisions, 0 PII/secrets, Rule 16 comments)
- [ ] `python3 -B -m unittest discover -s tests -v` passes on real disk
- [ ] Worked on a feature branch (`feat/<seat>/<chunk>`), not directly on `main`
- [ ] Active file claims released (or ready to release on merge)
