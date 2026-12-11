---
name: jp-business-days
description: 日本の祝日・営業日・銀行休業日の計算を実装するときに使う。内閣府CSVの利用、ハッピーマンデー、春分秋分の確定時期、振替休日、国民の休日、臨時の祝日、銀行休業日、締め支払サイクル、N営業日後の起算を扱う。「祝日」「営業日」「銀行休業日」「締め」「支払サイクル」「稼働日」が出てきたら必ず読む。
---

# 祝日・営業日計算の実装

## 祝日テーブルをハードコードしない

日本の祝日は**法改正・政令で変わる**。過去にも実例が多数ある。

- 2019年: 即位の日(5/1)・即位礼正殿の儀(10/22) が**その年限りの祝日**
- 2019年: 4/30 と 5/2 が「国民の休日」になり10連休が発生
- 2020-2021年: 東京五輪に合わせて海の日・スポーツの日・山の日が**年ごとに移動**
- 2016年: 山の日(8/11) が新設
- 2020年: 体育の日 → スポーツの日に改称
- 2007年: 昭和の日・みどりの日の再編

**正しい実装: 内閣府が公開する `syukujitsu.csv` を取り込む。**

```
https://www8.cao.go.jp/chosei/shukujitsu/syukujitsu.csv
```

- 文字コード **CP932**、ヘッダ行あり、`YYYY/M/D,祝日名` 形式
- 1955年以降〜翌年分までが収録されている
- **振替休日・国民の休日も含まれている**ので、自前で算出する必要がない

```python
import csv, io, requests
from datetime import datetime, date

URL = "https://www8.cao.go.jp/chosei/shukujitsu/syukujitsu.csv"

def load_holidays() -> dict[date, str]:
    raw = requests.get(URL, timeout=30).content.decode("cp932")
    r = csv.reader(io.StringIO(raw))
    next(r)                                     # ヘッダ
    return {datetime.strptime(d, "%Y/%m/%d").date(): n for d, n in r if d}
```

**運用設計**: CSV を起動時に毎回取得する実装にしない。DBまたはファイルにキャッシュし、**月1回程度のバッチで更新**する。取得失敗時は前回のデータで動作を継続する（祝日データが取れないだけでシステム停止させない）。

## 春分の日・秋分の日は前年2月まで確定しない

春分・秋分は天文観測に基づき、**前年2月1日の官報（暦要項）で翌年分が公告**される。

- 天文計算による近似式は存在するが、**法的な確定は官報**
- したがって **2年以上先の祝日は原則として確定できない**
- 長期の支払予定・契約スケジュールを自動生成する機能では、「確定済み期間」と「暫定期間」を区別して表示する

## ハッピーマンデーと国民の休日（CSVを使うなら実装不要）

参考として仕様を記す。CSV を使う場合は自前実装しないこと。

| 祝日 | 規則 |
|---|---|
| 成人の日 | 1月第2月曜 |
| 海の日 | 7月第3月曜 |
| 敬老の日 | 9月第3月曜 |
| スポーツの日 | 10月第2月曜 |

- **振替休日**: 祝日が日曜日の場合、その後の最も近い平日が休日
- **国民の休日**: 祝日と祝日に挟まれた平日が休日（例: 敬老の日と秋分の日が火・木になった年の水曜日）

## 銀行休業日（振込・引落の実装で必須）

銀行休業日 = **土曜・日曜・祝日・12月31日・1月1日〜1月3日**

```python
def is_bank_holiday(d: date, holidays: dict[date, str]) -> bool:
    if d.weekday() >= 5:                 # 土(5) 日(6)
        return True
    if d in holidays:
        return True
    if (d.month, d.day) in {(12, 31), (1, 1), (1, 2), (1, 3)}:
        return True
    return False
```

- **1月2日・3日が平日でも銀行は休み。** 祝日CSVには入っていないので別途加える
- **12月31日も同様**
- 全銀システムの稼働時間（モアタイムシステム）とは別概念。*振込の着金*と*営業日*を混同しない
- 手形交換所の休業日は銀行休業日と一致しない場合がある。手形を扱うなら別途確認

## N営業日の数え方（仕様確認が必須）

「3営業日後」の解釈は**現場によって違う**。必ず確認して定数化する。

```python
def add_business_days(start: date, n: int, holidays, include_start=False) -> date:
    """include_start=True なら起算日自身を1日目として数える"""
    d = start
    count = 1 if (include_start and not is_bank_holiday(start, holidays)) else 0
    while count < n:
        d += timedelta(days=1)
        if not is_bank_holiday(d, holidays):
            count += 1
    return d
```

- 「起算日を含む / 含まない」で1日ズレる。**支払期日の計算でクレームになる典型**
- 起算日が休業日だった場合の扱い（翌営業日から数え直すか）も確認する

## 締め支払サイクル

日本の商慣習では「月末締め翌月末払い」「20日締め翌月10日払い」などが使われる。

```python
from calendar import monthrange
from dateutil.relativedelta import relativedelta

def closing_date(d: date, closing_day: int) -> date:
    """closing_day=31 は月末を意味する"""
    last = monthrange(d.year, d.month)[1]
    return date(d.year, d.month, min(closing_day, last))

def payment_date(closing: date, months_later: int, pay_day: int,
                 holidays, shift: str = "next") -> date:
    """shift: 'next'=翌営業日 / 'prev'=前営業日 / 'none'=そのまま"""
    t = closing + relativedelta(months=months_later)
    last = monthrange(t.year, t.month)[1]
    d = date(t.year, t.month, min(pay_day, last))
    if shift == "none":
        return d
    step = 1 if shift == "next" else -1
    while is_bank_holiday(d, holidays):
        d += timedelta(days=step)
    return d
```

**実装上の必須ポイント:**

1. **月末は 31 固定ではない。** 2月は28/29日。`min(pay_day, last_day_of_month)` で丸める
2. **支払日が休業日のときの扱い**は取引先ごとに違う。`前営業日` と `翌営業日` の両方を設定できるようにする。月末払いで翌営業日にすると翌月になってしまうため、**月末締めは前営業日**が慣例として多い
3. 「月末締め翌月末払い」= 締め日の翌月の末日。`relativedelta(months=1)` を使う（30日加算ではない）
4. 年末年始をまたぐ支払は 12/31・1/1-3 が休業なので 12/30 または 1/4 に寄る

## 年度・四半期

- 会計年度は **4月1日〜翌年3月31日**（ただし会社ごとに決算期が異なる。設定値にする）
- 四半期は年度基準: Q1=4-6月, Q2=7-9月, Q3=10-12月, Q4=1-3月
- 暦年の四半期(1-3月がQ1)と混同しないこと。**レポート要件で必ず確認する**

```python
def fiscal_quarter(d: date, fy_start_month: int = 4) -> tuple[int, int]:
    """(年度, 四半期) を返す"""
    offset = (d.month - fy_start_month) % 12
    fy = d.year if d.month >= fy_start_month else d.year - 1
    return fy, offset // 3 + 1
```

## タイムゾーン

- 日本は **JST (UTC+9)**、サマータイムなし
- DBには **UTC で保存**し、表示時に JST へ変換するのが原則
- ただし「営業日」「締め日」は**JST の日付**で判定する。UTC の日付で締め処理をすると、JST 9時までの取引が前日扱いになる
- 日次バッチの境界は JST 00:00。UTC 15:00 に相当する

```python
from zoneinfo import ZoneInfo
JST = ZoneInfo("Asia/Tokyo")

def business_date(ts) -> date:
    """UTCタイムスタンプから業務日付(JST)を得る"""
    return ts.astimezone(JST).date()
```

## テストに必ず入れるケース

```
2019-05-01  即位の日 (その年限りの祝日)
2019-04-30  国民の休日
2020-07-23  海の日 (五輪で移動した年)
2021-07-22  海の日 (前年と違う日)
2026-01-02  平日だが銀行休業日
2026-12-31  平日だが銀行休業日
2月末日     月末払いの丸め (閏年含む)
支払日が日曜 前営業日/翌営業日の両パターン
2年先の春分 未確定として扱えるか
```

## チェックリスト

- [ ] 祝日を内閣府CSVから取得しているか（ハードコードしていないか）
- [ ] CSV をキャッシュし、取得失敗で停止しない設計か
- [ ] 1/2・1/3・12/31 を銀行休業日に加えているか
- [ ] N営業日の起算日の扱いを仕様確認したか
- [ ] 支払日が休業日のときの前/翌営業日を設定可能にしたか
- [ ] 月末日を 31 固定にしていないか
- [ ] 業務日付の判定を JST で行っているか
- [ ] 年度四半期と暦年四半期を区別したか

---

> **これは無料版（jp-business-lite）です。**
> 製品版 `jp-business` には以下のスキルが含まれます:
> `jp-encoding`（文字コード・波ダッシュ・機種依存文字・外字）/
> `jp-address`（郵便番号KEN_ALLの罠・住所正規化）/
> `jp-person-name`（氏名・異体字・ふりがな）/
> `jp-consumption-tax`（消費税の端数処理・割戻しと積上げ）/
> `jp-invoice`（インボイス制度・登録番号検証・経過措置）/
> `jp-densicho`（電子帳簿保存法）/
> `jp-zengin`（全銀フォーマット120バイト固定長）/
> `jp-form-layout`（帳票・PDF・禁則・均等割付）
> ＋ `/jp-audit`（コードベースの自動監査）`/jp-checklist`（要件確認シート生成）
