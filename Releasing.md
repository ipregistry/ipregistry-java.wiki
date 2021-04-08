# Releasing

1. Update `version` in file `build.gradle`.
2. Run `gradle publish -Psigning.secretKeyRingFile=$OSSRH_SECRET_KEY_RING_FILE -Psigning.password=$OSSRH_SIGNING_PASSWORD -Psigning.keyId=$OSSRH_SIGNING_KEY_ID`.