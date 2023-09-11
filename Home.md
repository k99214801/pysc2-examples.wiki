```
CREATE TABLE `user_additional_infos` (
  `id` bigint(20) NOT NULL,
  `latest_app_version` varchar(20) NOT NULL COMMENT 'verification_sms_check시(로그인 시) 갱신되는 최신 사용 앱버전 수집 필드',
  `migration_at` datetime DEFAULT NULL COMMENT '마이그레이션 날짜',
  `updated_at` datetime NOT NULL DEFAULT current_timestamp(),
  `created_at` datetime NOT NULL DEFAULT current_timestamp(),
  `origin_system_version` tinyint(4) DEFAULT NULL COMMENT '가입시점의 system_version',
  `is_migrated` tinyint(4) NOT NULL DEFAULT 0 COMMENT '마이그레이션 완료 여부(0: 미완료, 1: 완료)',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```