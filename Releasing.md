# Releasing

1. Update `version` in file `build.gradle`.
2. Run `gradle publish -Psigning.secretKeyRingFile=$OSSRH_SECRET_KEY_RING_FILE -Psigning.password=$OSSRH_SIGNING_PASSWORD -Psigning.keyId=$OSSRH_SIGNING_KEY_ID`.
3. Create and push tag.
4. Open [https://oss.sonatype.org](https://oss.sonatype.org), authenticate, close the staging repository and release.