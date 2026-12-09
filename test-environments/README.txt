Two test servers for ComplianceScan

secured-server    expected score 100 (grade A, risk Low)
vulnerable-server expected score 0   (grade F, risk Critical)

Website: Scanner tab > drop ONE server folder (or this whole folder to get both).
Python tool: python -m cscan scan test-environments/secured-server
