import json
from datetime import datetime

def generate_report(logs, threshold=3):
    failed_attempts = {}
    for line in logs:
        parts = line.split()
        ip = parts[1]
        if "failed" in line:
            if ip in failed_attempts:
                failed_attempts[ip] += 1
            else:
                failed_attempts[ip] = 1

    suspicious_ips = []
    for ip, count in failed_attempts.items():
        if count > threshold:
            suspicious_ips.append({
                "ip": ip,
                "failed_attempts": count,
                "status": "blocked" if count > 5 else "monitor"
            })

    report = {
        "report_date": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "total_events": len(logs),
        "total_suspicious": len(suspicious_ips),
        "suspicious_ips": suspicious_ips
    }
    return report

# ← функция save_report_json теперь отдельно, на том же уровне, что и generate_report
if __name__ == "__main__":
    logs = [
    "10:00 5.5.5.5 22 failed",
    "10:01 5.5.5.5 22 failed",
    "10:02 5.5.5.5 22 failed",
    "10:03 5.5.5.5 22 failed",
    "10:04 5.5.5.5 22 success",
    "10:05 10.0.0.2 22 failed",
    "10:06 10.0.0.2 22 failed",
    "10:07 10.0.0.2 22 success",
    "10:08 192.168.1.1 443 allowed",
    "10:09 192.168.1.1 443 allowed"
]  # твои логи

    report = generate_report(logs, threshold=3)
    
    # Выводим JSON прямо в консоль (вместо сохранения в файл)
    print("\n📄 ОТЧЁТ В ФОРМАТЕ JSON:")
    print(json.dumps(report, indent=4, ensure_ascii=False))
    
    print("\n📊 ОТЧЁТ (кратко)")
    print(f"Всего событий: {report['total_events']}")
    print(f"Подозрительных IP: {report['total_suspicious']}")
    for ip_info in report["suspicious_ips"]:
        print(f"  - {ip_info['ip']}: {ip_info['failed_attempts']} попыток ({ip_info['status']})")
