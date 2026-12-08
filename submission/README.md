# Bài nộp Day 21 · DMS Annotation & Quality Lab (`day21-g03`)

## Phiên bản công cụ & guideline

- `CVAT 2.82.1, dms_lab 1.1.0, guideline dms-lab-v1.1`
- Python 3.11.18 (`.venv`), macOS (Apple Silicon)

## Lệnh chạy lại kết quả

```bash
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --cvat on
python -m dms_lab create-tasks --clips all --apply
python -m dms_lab create-tasks --clips c1 --replica 2 --apply

# Xuất lượt đầu (before) & bản overlap (-r2)
python -m dms_lab export --out exports/before
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# Sau khi review và sửa nhãn trên CVAT, xuất lượt sau (after)
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# Đo đồng thuận overlap và ra quyết định QC
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

## Đóng góp (Bài làm cá nhân)

Bài thực hành được thực hiện cá nhân toàn bộ các vai trò (Annotator, Reviewer, Data Engineer).

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| NguyenChiTai | Annotator / Reviewer / Data Engineer | Thiết lập CVAT cục bộ, gán nhãn toàn bộ 8 task (`c1`, `c2`, `c3`, overlap `c1-r2`), làm sạch ZIP, chạy `normalize`/`check`/`compare`/`qc`, review & sửa 23 lỗi QC, lập phiếu QC và viết báo cáo. |
