"""
Fake Job Detector
Author: Pranali Telange
Description: Detects fake job postings based on suspicious keywords
             and calculates a risk score.
"""

class FakeJobDetector:
    def __init__(self):
        self.fake_indicators = {
            "registration fee": 30,
            "pay to join": 30,
            "send otp": 30,
            "aadhaar number": 25,
            "bank details": 25,
            "password": 25,
            "earn 50000 daily": 25,
            "work 1 hour earn": 20,
            "whatsapp only": 15,
            "no interview direct joining": 20,
            "pay for certificate": 20,
        }

        self.trust_indicators = {
            "interview": -10,
            "official website": -10,
            "offer letter": -10,
        }

    def analyze(self, job_text: str) -> dict:
        """Analyze job description and return risk score and findings."""
        text = job_text.lower()
        risk_score = 0
        findings = []

        for keyword, score in self.fake_indicators.items():
            if keyword in text:
                risk_score += score
                findings.append(f"[RISK] '{keyword}' - Common in fake jobs")

        for keyword, score in self.trust_indicators.items():
            if keyword in text:
                risk_score += score
                findings.append(f"[TRUST] '{keyword}' - Sign of a genuine job")

        risk_score = max(0, min(100, risk_score))
        return {"score": risk_score, "findings": findings}

    def get_verdict(self, score: int) -> str:
        """Return verdict based on risk score."""
        if score >= 50:
            return "FAKE JOB - Do Not Apply"
        elif score >= 25:
            return "DOUBTFUL - Verify Company Before Applying"
        else:
            return "LOOKS SAFE - Still Verify Once"

def main():
    detector = FakeJobDetector()
    print("=" * 40)
    print("      FAKE JOB DETECTOR")
    print("=" * 40)

    while True:
        text = input("\nPaste job description (type 'exit' to quit): ")
        if text.lower() == "exit":
            print("\nThank you for using Fake Job Detector!")
            break

        result = detector.analyze(text)
        verdict = detector.get_verdict(result["score"])

        print(f"\nRisk Score: {result['score']}%")
        print(f"Verdict: {verdict}")
        print("-" * 40)
        for finding in result["findings"]:
            print(finding)

if __name__ == "__main__":
    main()