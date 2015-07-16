#Simple Risk Search

A simple risk search for scoring users, can be as easy as:

index=_audit sourcetype=audittrail user=*

#Hashed and Encrypted Risk Search

index=_audit sourcetype=audittrail user=* 
| eval user_hash=user 
| hash algorithm=sha256 user_hash 
| crypt mode=e key=/opt/splunk/etc/apps/SA-hypercrypto/lib/public.pem user _raw 
| eval decrypt_command="crypt mode=d key=/opt/splunk/etc/apps/SA-hypercrypto/lib/private.pem user _raw" 
| table _time, user_hash, user, _raw, decrypt_command