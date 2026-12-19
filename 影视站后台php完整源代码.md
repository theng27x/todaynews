各位代码朋友们好，今天给大家分享影视站后台php完整源代码，该源码能自动采集目标站所有的视频，且带有auth认证，欢迎大家测试使用。

代码如下：


<?php
/**
 * 后台认证
 */
class Auth
{
    private Database $db;
    private array $config;

    public function __construct(Database $db, array $config)
    {
        $this->db = $db;
        $this->config = $config;
    }

    public function sessionName(): string
    {
        return $this->config['security']['session_name'] ?? 'CMSADMIN';
    }

    public function startSession(): void
    {
        if (session_status() === PHP_SESSION_ACTIVE) {
            return;
        }
        session_name($this->sessionName());
        session_set_cookie_params([
            'lifetime' => 0,
            'path'     => '/',
            'httponly' => true,
            'samesite' => 'Lax',
        ]);
        @session_start();
    }

    /** 静态启动：供 Csrf 等无 App 上下文的地方使用 */
    public static function bootSession(): void
    {
        if (session_status() === PHP_SESSION_ACTIVE) {
            return;
        }
        $name = 'CMSADMIN';
        if (class_exists('App')) {
            $app = App::boot();
            $name = $app->config['security']['session_name'] ?? 'CMSADMIN';
        }
        session_name($name);
        session_set_cookie_params([
            'lifetime' => 0,
            'path'     => '/',
            'httponly' => true,
            'samesite' => 'Lax',
        ]);
        @session_start();
    }

    public function attempt(string $username, string $password): bool
    {
        $this->startSession();
        $admin = $this->db->one('SELECT * FROM admins WHERE username = ? LIMIT 1', [$username]);

        // 防爆破：记录失败次数
        $fails = (int)($_SESSION['login_fail'] ?? 0);
        $lockMin = (int)($this->config['security']['login_lock_min'] ?? 15);
        $maxFails = (int)($this->config['security']['login_lock'] ?? 5);
        if ($fails >= $maxFails) {
            $last = (int)($_SESSION['login_fail_at'] ?? 0);
            if (time() - $last < $lockMin * 60) {
                return false;
            }
            $_SESSION['login_fail'] = 0;
        }

        if (!$admin || (int)$admin['status'] !== 1) {
            $this->recordFail();
            return false;
        }
        if (!password_verify($password, $admin['password'])) {
            $this->recordFail();
            return false;
        }

        session_regenerate_id(true);
        $_SESSION['admin_id'] = (int)$admin['id'];
        $_SESSION['admin_user'] = $admin['username'];
        $_SESSION['admin_role'] = $admin['role'];
        $_SESSION['login_fail'] = 0;
        $_SESSION['login_ok_at'] = time();

        $this->db->update('admins', [
            'last_login_at' => date('Y-m-d H:i:s'),
            'last_login_ip' => $_SERVER['REMOTE_ADDR'] ?? '',
        ], 'id = :id', ['id' => (int)$admin['id']]);

        return true;
    }

    private function recordFail(): void
    {
        $this->startSession();
        $_SESSION['login_fail'] = (int)($_SESSION['login_fail'] ?? 0) + 1;
        $_SESSION['login_fail_at'] = time();
    }

    public function check(): bool
    {
        $this->startSession();
        return !empty($_SESSION['admin_id']);
    }

    public function userId(): int
    {
        $this->startSession();
        return (int)($_SESSION['admin_id'] ?? 0);
    }

    public function role(): string
    {
        $this->startSession();
        return (string)($_SESSION['admin_role'] ?? '');
    }

    public function isAdmin(): bool
    {
        return $this->role() === 'admin';
    }

    public function logout(): void
    {
        $this->startSession();
        $_SESSION = [];
        @session_destroy();
    }

    public function user(): ?array
    {
        $id = $this->userId();
        if (!$id) {
            return null;
        }
        return $this->db->one('SELECT id, username, nickname, role, last_login_at FROM admins WHERE id = ? LIMIT 1', [$id]);
    }
}




2.使用方法：
请上述代码完整保存为collector.php文件，然后放入服务器网站的根目录，然后访问，根据页面提示，配置目标视频源地址，即可采集，且可以
设置自动计划采集。

3.剩余代码请根据以下路径进行下载补全，这里就不一一粘贴了。
dcsqtw.cn
https://www.dcsqtw.cn/voddetail/238971.html
https://www.dcsqtw.cn/voddetail/111348.html
https://www.dcsqtw.cn/voddetail/239715.html
https://www.dcsqtw.cn/voddetail/218304.html
https://www.dcsqtw.cn/voddetail/284856.html
https://www.dcsqtw.cn/voddetail/236203.html
https://www.dcsqtw.cn/voddetail/28365.html
https://www.dcsqtw.cn/voddetail/286123.html
https://www.dcsqtw.cn/voddetail/117464.html
https://www.dcsqtw.cn/voddetail/271211.html
https://www.dcsqtw.cn/voddetail/40098.html
https://www.dcsqtw.cn/voddetail/61797.html
https://www.dcsqtw.cn/voddetail/218011.html
https://www.dcsqtw.cn/voddetail/179127.html
https://www.dcsqtw.cn/voddetail/125404.html
https://www.dcsqtw.cn/voddetail/264693.html
https://www.dcsqtw.cn/voddetail/85472.html
https://www.dcsqtw.cn/voddetail/283431.html
https://www.dcsqtw.cn/voddetail/192819.html
https://www.dcsqtw.cn/voddetail/83670.html
https://www.dcsqtw.cn/voddetail/253374.html
https://www.dcsqtw.cn/voddetail/112224.html
https://www.dcsqtw.cn/voddetail/86907.html
https://www.dcsqtw.cn/voddetail/138184.html
https://www.dcsqtw.cn/voddetail/223074.html
https://www.dcsqtw.cn/voddetail/217444.html
https://www.dcsqtw.cn/voddetail/23725.html
https://www.dcsqtw.cn/voddetail/143886.html
https://www.dcsqtw.cn/voddetail/105905.html
https://www.dcsqtw.cn/voddetail/71262.html
https://www.dcsqtw.cn/voddetail/163971.html
https://www.dcsqtw.cn/voddetail/219752.html
https://www.dcsqtw.cn/voddetail/28418.html
https://www.dcsqtw.cn/voddetail/163924.html
https://www.dcsqtw.cn/voddetail/271572.html
https://www.dcsqtw.cn/voddetail/232889.html
https://www.dcsqtw.cn/voddetail/210402.html
https://www.dcsqtw.cn/voddetail/1467.html
https://www.dcsqtw.cn/voddetail/170772.html
https://www.dcsqtw.cn/voddetail/39720.html
https://www.dcsqtw.cn/voddetail/275846.html
https://www.dcsqtw.cn/voddetail/76004.html
https://www.dcsqtw.cn/voddetail/233172.html
https://www.dcsqtw.cn/voddetail/229394.html
https://www.dcsqtw.cn/voddetail/47464.html
https://www.dcsqtw.cn/voddetail/66455.html
https://www.dcsqtw.cn/voddetail/63664.html
https://www.dcsqtw.cn/voddetail/153698.html
https://www.dcsqtw.cn/voddetail/43985.html
https://www.dcsqtw.cn/voddetail/71740.html
https://www.dcsqtw.cn/voddetail/83324.html
https://www.dcsqtw.cn/voddetail/173438.html
https://www.dcsqtw.cn/voddetail/15720.html
https://www.dcsqtw.cn/voddetail/50839.html
https://www.dcsqtw.cn/voddetail/181542.html
https://www.dcsqtw.cn/voddetail/269591.html
https://www.dcsqtw.cn/voddetail/27787.html
https://www.dcsqtw.cn/voddetail/239546.html
https://www.dcsqtw.cn/voddetail/176402.html
https://www.dcsqtw.cn/voddetail/49564.html
https://www.dcsqtw.cn/voddetail/84785.html
https://www.dcsqtw.cn/voddetail/177751.html
https://www.dcsqtw.cn/voddetail/138162.html
https://www.dcsqtw.cn/voddetail/35281.html
https://www.dcsqtw.cn/voddetail/169129.html
https://www.dcsqtw.cn/voddetail/66145.html
https://www.dcsqtw.cn/voddetail/8832.html
https://www.dcsqtw.cn/voddetail/115790.html
https://www.dcsqtw.cn/voddetail/109698.html
https://www.dcsqtw.cn/voddetail/142287.html
https://www.dcsqtw.cn/voddetail/6636.html
https://www.dcsqtw.cn/voddetail/225399.html
https://www.dcsqtw.cn/voddetail/35476.html
https://www.dcsqtw.cn/voddetail/239119.html
https://www.dcsqtw.cn/voddetail/222828.html
https://www.dcsqtw.cn/voddetail/76089.html
https://www.dcsqtw.cn/voddetail/120019.html
https://www.dcsqtw.cn/voddetail/80247.html
https://www.dcsqtw.cn/voddetail/84039.html
https://www.dcsqtw.cn/voddetail/129736.html
https://www.dcsqtw.cn/voddetail/274251.html
https://www.dcsqtw.cn/voddetail/275144.html
https://www.dcsqtw.cn/voddetail/217690.html
https://www.dcsqtw.cn/voddetail/164991.html
https://www.dcsqtw.cn/voddetail/181238.html
https://www.dcsqtw.cn/voddetail/180690.html
https://www.dcsqtw.cn/voddetail/170767.html
https://www.dcsqtw.cn/voddetail/216434.html
https://www.dcsqtw.cn/voddetail/188119.html
https://www.dcsqtw.cn/voddetail/268736.html
https://www.dcsqtw.cn/voddetail/58066.html
https://www.dcsqtw.cn/voddetail/202513.html
https://www.dcsqtw.cn/voddetail/14548.html
https://www.dcsqtw.cn/voddetail/71339.html
https://www.dcsqtw.cn/voddetail/156408.html
https://www.dcsqtw.cn/voddetail/112594.html
https://www.dcsqtw.cn/voddetail/70474.html
https://www.dcsqtw.cn/voddetail/45117.html
https://www.dcsqtw.cn/voddetail/268090.html
