Phần 1 - Phân tích logic

JWT không hợp lệ vì hệ thống sử dụng hai Secret Key khác nhau cho quá trình ký (sign) và xác thực (verify) token.

Ban đầu token được tạo bằng:

Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);

và được ký bằng:

.signWith(key, SignatureAlgorithm.HS256)

Tuy nhiên khi xác thực lại sử dụng:

Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);

Đây là một Secret Key hoàn toàn mới được sinh ngẫu nhiên. Vì JWT được ký bằng key nhưng lại xác thực bằng differentKey, chữ ký (signature) trong token không khớp với chữ ký được tính toán lại trong quá trình kiểm tra.

Cơ chế xác thực JWT hoạt động như sau:

Tạo JWT bằng Secret Key.
JWT chứa phần Signature được tạo từ Secret Key đó.
Khi xác thực, hệ thống dùng chính Secret Key ban đầu để tính lại Signature.
Nếu Signature mới trùng với Signature trong token → JWT hợp lệ.
Nếu sử dụng Secret Key khác → Signature không khớp → JWT không hợp lệ.

Do đó lỗi xảy ra vì:

Ký JWT bằng key A
↓
Xác thực JWT bằng key B
↓
Signature không khớp
↓
Invalid JWT

Để JWT được xác thực thành công, phải sử dụng cùng một Secret Key cho cả quá trình tạo và xác minh token.