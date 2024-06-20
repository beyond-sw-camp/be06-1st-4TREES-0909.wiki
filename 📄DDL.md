# 📄 DDL 
```sql
create database groupbuying DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
CREATE TABLE `USER` (
	`user_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`user_type`	varchar(20)	NOT NULL	COMMENT 'inapp, kakao, google, naver',
	`user_name`	varchar(20)	NOT NULL,
	`user_email`	varchar(50)	NOT NULL,
	`user_password`	varchar(32)	NULL,
	`user_phone_number`	varchar(20)	NOT NULL,
	`user_birth`	date	NOT NULL,
	`user_sex`	varchar(1)	NOT NULL,
	`user_point`	int	NULL	DEFAULT 0,
	`user_status`	varchar(10)	NULL	DEFAULT '활동'	COMMENT '활동 휴면 탈퇴',
	`user_regdate`	datetime	NULL	DEFAULT CURRENT_TIMESTAMP,
	`user_quitedate`	datetime	NULL,
	`user_email_status`	boolean	NOT NULL	DEFAULT false	COMMENT 'T/F',
	`user_phone_status`	boolean	NOT NULL	DEFAULT false	COMMENT 'T/F'
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `PRODUCT` (
	`product_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`company_idx`	bigint	NOT NULL,
	`product_name`	varchar(100)	NULL,
	`product_content`	text	NULL,
	`product_price`	bigint	NULL,
	`product_regdate`	datetime	NULL	DEFAULT CURRENT_TIMESTAMP,
	`product_modifydate`	datetime	NULL,
	`product_status`	varchar(10)	NULL	DEFAULT '등록' COMMENT '등록, 삭제'
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `COUPON` (
	`coupon_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`coupon_name`	varchar(30)	NOT NULL,
	`coupon_ price`	int	NULL,
	`coupon_content`	text	NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `BID` (
	`bid_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`product_idx`	bigint	NOT NULL,
	`gpby_idx`	bigint	NOT NULL,
	`bid_price`	bigint	NULL,
	`bid_status`	varchar(10)	NULL	DEFAULT '등록' COMMENT '등록, 취소, 수정',
	`bid_select`	boolean	NULL	DEFAULT false COMMENT 'true, false',
	`bid_regdate`	datetime	NULL	DEFAULT CURRENT_TIMESTAMP,
	`bid_deldate`	datetime	NULL,
	`bid_modifydate`	datetime	NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `ADDRESS` (
	`address_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`address_info`	varchar(50)	NULL,
	`address_default`	boolean	NULL,
	`user_idx`	bigint	NOT NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `PAYMENT_METHOD` (
	`payment_method_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`user_idx`	bigint	NOT NULL,
	`payment_method_name`	varchar(20)	NOT NULL,
	`card_company`	varchar(10)	NOT NULL,
	`card_number`	varchar(20)	NOT NULL,
	`card_cvc`	varchar(3)	NOT NULL,
	`card_y_enddate`	varchar(2)	NOT NULL	COMMENT 'YY',
	`card_m_enddate`	varchar(2)	NOT NULL	COMMENT 'MM',
	`card_pwd` varchar(4)	NOT NULL	COMMENT '4자리숫자'
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `COMPANY` (
	`company_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`company_name`	varchar(20)	NOT NULL,
	`company_email`	varchar(50)	NOT NULL,
	`company_password`	char(32)	NOT NULL,
	`company_birth`	date	NOT NULL,
	`company_sex`	varchar(1)	NOT NULL,
	`company_phone_number`	varchar(20)	NOT NULL,
	`company_address`	varchar(50)	NOT NULL,
	`company_account`	varchar(20)	NOT NULL,
	`company_bank`	varchar(10)	NULL,
	`company_depo_name`	varchar(20)	NULL,
	`company_reg_num`	varchar(10)	NOT NULL,
	`company_ip`	varchar(20)	NOT NULL,
	`company_status`	varchar(20)	NOT NULL	DEFAULT '활동'	COMMENT '활동, 휴면, 탈퇴',
	`company_regdate`	datetime	NOT NULL	DEFAULT CURRENT_TIMESTAMP,
	`company_quitedate`	datetime	NULL,
	`company_email_status`	boolean	NOT NULL	DEFAULT false,
	`company_phone_status`	boolean	NOT NULL	DEFAULT false
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `GROUP_BUY` (
	`gpby_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`category_idx`	bigint	NOT NULL,
	`user_idx`	bigint	NOT NULL,
	`gpby_title`	varchar(100)	NOT NULL,
	`gpby_content`	text	NOT NULL,
	`gpby_regdate`	datetime	NOT NULL	DEFAULT CURRENT_TIMESTAMP,
	`gpby_bid_enddate`	datetime	NULL,
	`gpby_startdate`	datetime	NULL,
	`gpby_enddate`	datetime	NULL,
	`gpby_status`	varchar(10)	NOT NULL  DEFAULT '입찰 대기'	COMMENT '입찰 대기, 진행, 완료, 취소, 실패',
	`gpby_quantity`	int	NOT NULL,
	`gpby_fin_enddate`	datetime	NULL	COMMENT '최종 협상까지 끝난 일시'
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `ORDER` (
	`order_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`user_idx`	bigint	NOT NULL,
	`gpby_idx`	bigint	NOT NULL,
	`order_address`	varchar(50)	NOT NULL,
	`order_count`	int	NOT NULL	DEFAULT 1	COMMENT '최소 1개 이상 구매',
	`order_card_company`	varchar(10)	NOT NULL,
	`order_card_number`	varchar(20)	NOT NULL,
	`order_card_cvc`	varchar(3)	NOT NULL,
	`order_card_y_enddate`	varchar(2)	NOT NULL	COMMENT 'YY',
	`order_card_m_enddate`	varchar(2)	NOT NULL	COMMENT 'MM',
	`order_card_pwd`	varchar(4)	NOT NULL	COMMENT '4자리숫자',
	`order_status`	        varchar(10)	NOT NULL        DEFAULT '주문' 	COMMENT '주문, 취소, 완료',
	`order_startdate`	datetime	NOT NULL	DEFAULT CURRENT_TIMESTAMP,
	`order_cancdate`	datetime	NULL,
	`order_comdate`	        datetime	NULL,
	`delivery_number`	varchar(30)	NULL	COMMENT '발송시 입력됨',
	`pay_status`	        varchar(10)	NOT NULL	DEFAULT '대기'	COMMENT '대기, 완료, 실패, 취소'
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `FAVORITES` (
	`fav_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`gpby_idx`	bigint	NOT NULL,
	`user_idx`	bigint	NOT NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `QnA` (
	`qna_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`user_idx`	bigint	NOT NULL,
	`product_idx`	bigint	NOT NULL,
	`qna_title`	varchar(30)	NULL,
	`qna_content`	varchar(100)	NULL,
	`qna_write_date`	datetime	NULL	DEFAULT CURRENT_TIMESTAMP,
	`qna_answer`	varchar(100)	NULL,
	`qna_answer_date`	datetime	NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `COMPANY_INFO` (
	`com_info_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`com_info_name`	varchar(30)	NULL,
	`com_info_address`	varchar(30)	NULL,
	`com_info_type`	varchar(20)	NULL,
	`com_info_intro`	text	NULL,
	`company_idx`	bigint	NOT NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `USER_COUPON` (
	`user_coupon_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`coupon_issued_date`	datetime	NULL,
	`coupon_expiration_date`	datetime	NULL,
	`coupon_status`	varchar(20)	NULL	DEFAULT 0,
	`user_idx`	bigint	NOT NULL,
	`coupon_idx`	bigint	NOT NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `CATEGORY` (
	`category_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`category_name`	varchar(30)	NOT NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `PRODUCT_IMG` (
	`prodcut_img_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`product_img_path`	varchar(255)	NULL,
	`product_idx`	bigint	NOT NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `EMAIL_AUTH` (
	`auth_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`user_idx`	bigint	NOT NULL,
	`auth_code`	varchar(50)	NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `COMPANY_EMAIL_AUTH` (
	`auth_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`company_idx`	bigint	NOT NULL,
	`auth_code`	varchar(50)	NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `PHONE_AUTH` (
	`auth_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`user_idx`	bigint	NOT NULL,
	`auth_code`	int(6)	NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `COMPANY_PHONE_AUTH` (
	`auth_idx`	bigint	NOT NULL PRIMARY KEY auto_increment,
	`company_idx`	bigint	NOT NULL,
	`auth_code`	int(6)	NULL
) CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE `PRODUCT` ADD CONSTRAINT `FK_COMPANY_INFO_TO_PRODUCT_1` FOREIGN KEY (
	`company_idx`
)
REFERENCES `COMPANY_INFO` (
	`com_info_idx`
);

ALTER TABLE `BID` ADD CONSTRAINT `FK_PRODUCT_TO_BID_1` FOREIGN KEY (
	`product_idx`
)
REFERENCES `PRODUCT` (
	`product_idx`
);

ALTER TABLE `BID` ADD CONSTRAINT `FK_GROUP_BUY_TO_BID_1` FOREIGN KEY (
	`gpby_idx`
)
REFERENCES `GROUP_BUY` (
	`gpby_idx`
);

ALTER TABLE `ADDRESS` ADD CONSTRAINT `FK_USER_TO_ADDRESS_1` FOREIGN KEY (
	`user_idx`
)
REFERENCES `USER` (
	`user_idx`
);

ALTER TABLE `PAYMENT_METHOD` ADD CONSTRAINT `FK_USER_TO_PAYMENT_METHOD_1` FOREIGN KEY (
	`user_idx`
)
REFERENCES `USER` (
	`user_idx`
);

ALTER TABLE `GROUP_BUY` ADD CONSTRAINT `FK_CATEGORY_TO_GROUP_BUY_1` FOREIGN KEY (
	`category_idx`
)
REFERENCES `CATEGORY` (
	`category_idx`
);

ALTER TABLE `GROUP_BUY` ADD CONSTRAINT `FK_USER_TO_GROUP_BUY_1` FOREIGN KEY (
	`user_idx`
)
REFERENCES `USER` (
	`user_idx`
);

ALTER TABLE `ORDER` ADD CONSTRAINT `FK_USER_TO_ORDER_1` FOREIGN KEY (
	`user_idx`
)
REFERENCES `USER` (
	`user_idx`
);

ALTER TABLE `ORDER` ADD CONSTRAINT `FK_GROUP_BUY_TO_ORDER_1` FOREIGN KEY (
	`gpby_idx`
)
REFERENCES `GROUP_BUY` (
	`gpby_idx`
);

ALTER TABLE `FAVORITES` ADD CONSTRAINT `FK_GROUP_BUY_TO_FAVORITES_1` FOREIGN KEY (
	`gpby_idx`
)
REFERENCES `GROUP_BUY` (
	`gpby_idx`
);

ALTER TABLE `FAVORITES` ADD CONSTRAINT `FK_USER_TO_FAVORITES_1` FOREIGN KEY (
	`user_idx`
)
REFERENCES `USER` (
	`user_idx`
);

ALTER TABLE `QnA` ADD CONSTRAINT `FK_USER_TO_QnA_1` FOREIGN KEY (
	`user_idx`
)
REFERENCES `USER` (
	`user_idx`
);

ALTER TABLE `QnA` ADD CONSTRAINT `FK_PRODUCT_TO_QnA_1` FOREIGN KEY (
	`product_idx`
)
REFERENCES `PRODUCT` (
	`product_idx`
);

ALTER TABLE `COMPANY_INFO` ADD CONSTRAINT `FK_COMPANY_TO_COMPANY_INFO_1` FOREIGN KEY (
	`company_idx`
)
REFERENCES `COMPANY` (
	`company_idx`
);

ALTER TABLE `USER_COUPON` ADD CONSTRAINT `FK_USER_TO_USER_COUPON_1` FOREIGN KEY (
	`user_idx`
)
REFERENCES `USER` (
	`user_idx`
);

ALTER TABLE `USER_COUPON` ADD CONSTRAINT `FK_COUPON_TO_USER_COUPON_1` FOREIGN KEY (
	`coupon_idx`
)
REFERENCES `COUPON` (
	`coupon_idx`
);

ALTER TABLE `PRODUCT_IMG` ADD CONSTRAINT `FK_PRODUCT_TO_PRODUCT_IMG_1` FOREIGN KEY (
	`product_idx`
)
REFERENCES `PRODUCT` (
	`product_idx`
);

ALTER TABLE `EMAIL_AUTH` ADD CONSTRAINT `FK_USER_TO_EMAIL_AUTH_1` FOREIGN KEY (
	`user_idx`
)
REFERENCES `USER` (
	`user_idx`
);

ALTER TABLE `COMPANY_EMAIL_AUTH` ADD CONSTRAINT `FK_COMPANY_TO_COMPANY_EMAIL_AUTH_1` FOREIGN KEY (
	`company_idx`
)
REFERENCES `COMPANY` (
	`company_idx`
);

ALTER TABLE `PHONE_AUTH` ADD CONSTRAINT `FK_USER_TO_PHONE_AUTH_1` FOREIGN KEY (
	`user_idx`
)
REFERENCES `USER` (
	`user_idx`
);

ALTER TABLE `COMPANY_PHONE_AUTH` ADD CONSTRAINT `FK_COMPANY_TO_COMPANY_PHONE_AUTH_1` FOREIGN KEY (
	`company_idx`
)
REFERENCES `COMPANY` (
	`company_idx`
);


```