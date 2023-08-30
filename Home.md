
```
CREATE TABLE `alliance_woori_point_records` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `process_id` bigint(20) NOT NULL COMMENT '적립 처리 작업 아이디',
  `approve_code` tinyint(4) NOT NULL COMMENT '승인 구분코드',
  `ci_no` varchar(90) NOT NULL COMMENT 'CI 번호',
  `ocr_date` varchar(90) NOT NULL COMMENT '발생일(매출접수일)',
  `woori_card_approve_no` varchar(10) NOT NULL COMMENT '우리카드 승인번호',
  `origin_transaction_ocr_date` datetime DEFAULT NULL COMMENT '원거래 발생일(승인 취소일 경우에만 존재)',
  `origin_transaction_receipt_no` varchar(10) DEFAULT NULL COMMENT '원거래 승인번호(승인 취소일 경우에만 존재)',
  `apply_amount` bigint(20) NOT NULL COMMENT '적용매출금액',
  `point_accumulate_rate` int(11) NOT NULL COMMENT '포인트 적립율',
  `point_accumulate_amount` bigint(20) NOT NULL COMMENT '적립 포인트 금액',
  `merchant_no` varchar(10) DEFAULT NULL COMMENT '가맹점 번호',
  `merchant_name` varchar(50) DEFAULT NULL COMMENT '가맹점 이름',
  `card_service_code` varchar(10) NOT NULL COMMENT '카드 서비스코드',
  `created_at` datetime NOT NULL DEFAULT current_timestamp() COMMENT '생성 날짜',
  `updated_at` datetime NOT NULL DEFAULT current_timestamp() COMMENT '수정 날짜',
  `reject_reason` varchar(255) DEFAULT NULL COMMENT '실패시 실패 사유',
  PRIMARY KEY (`id`),
  KEY `idx_alliance_woori_point_records_process_id` (`process_id`),
  KEY `idx_alliance_woori_point_records_ci` (`ci_no`)
) ENGINE=InnoDB AUTO_INCREMENT=1029 DEFAULT CHARSET=utf8

CREATE TABLE `alliance_woori_point_process` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `process_date` varchar(10) NOT NULL COMMENT '처리 날짜(YYYYMM)',
  `transfer_date` bigint(20) NOT NULL COMMENT '거래 일자(YYYYMMDD)',
  `status` tinyint(4) NOT NULL DEFAULT 0 COMMENT '0: 처리 전, 1: 처리 시작, 2: 처리 완료, 3: 처리 실패',
  `fail_reason` varchar(255) DEFAULT NULL COMMENT '처리 실패했을 때 메시지',
  `total_count` int(11) NOT NULL DEFAULT 0 COMMENT '총 건수',
  `total_point_accumulate_amount` bigint(20) NOT NULL DEFAULT 0 COMMENT '총 누적포인트 금액',
  `process_count` int(11) NOT NULL DEFAULT 0 COMMENT '배치 처리 총 건수',
  `process_point_accumulate_amount` int(11) NOT NULL DEFAULT 0 COMMENT '배치 총 누적포인트 금액',
  `created_at` datetime NOT NULL DEFAULT current_timestamp() COMMENT '생성 날짜',
  `updated_at` datetime NOT NULL DEFAULT current_timestamp() COMMENT '수정 날짜',
  PRIMARY KEY (`id`),
  KEY `idx_alliance_woori_point_records_transaction_date` (`transfer_date`),
  KEY `idx_alliance_woori_point_records_status` (`status`)
) ENGINE=InnoDB AUTO_INCREMENT=131 DEFAULT CHARSET=utf8
```