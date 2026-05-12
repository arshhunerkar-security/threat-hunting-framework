# Hunt 001 — Encoded PowerShell Detection

## ATT&CK Technique

T1059.001

## Detection Query

```spl
index=sysmon CommandLine="*EncodedCommand*"
```

## Results

43 suspicious executions identified.

## Conclusion

High-confidence malicious staging behavior.
