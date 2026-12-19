各位代码朋友们好，今天给大家分享短剧站基于sqlite数据库php完整源代码，改源码能使页面缓存大幅度缩减，且提高数据库运行速度，且带有auth认证，欢迎大家测试使用。

代码如下：


<?php

/**
 * 数据库封装 (PDO 单例)
 * 默认 SQLite，可切 MySQL
 */
class Database
{
    private static ?Database $instance = null;
    private ?PDO $pdo = null;
    private array $config;

    private function __construct(array $config)
    {
        $this->config = $config;
        $this->connect();
    }

    public static function instance(array $config): Database
    {
        if (self::$instance === null) {
            self::$instance = new self($config);
        }
        return self::$instance;
    }

    private function connect(): void
    {
        $type = $this->config['type'] ?? 'sqlite';
        try {
            if ($type === 'sqlite') {
                $path = $this->config['path'];
                if (!is_dir(dirname($path))) {
                    @mkdir(dirname($path), 0755, true);
                }
                $this->pdo = new PDO('sqlite:' . $path, null, null, [
                    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                ]);
                $this->pdo->exec('PRAGMA journal_mode = WAL');
                $this->pdo->exec('PRAGMA synchronous = NORMAL');
                $this->pdo->exec('PRAGMA busy_timeout = 5000');
                $this->pdo->exec('PRAGMA cache_size = -64000');
                $this->pdo->exec('PRAGMA temp_store = MEMORY');
            } else {
                $dsn = sprintf(
                    'mysql:host=%s;port=%d;dbname=%s;charset=%s',
                    $this->config['host'],
                    $this->config['port'],
                    $this->config['name'],
                    $this->config['charset'] ?? 'utf8mb4'
                );
                $this->pdo = new PDO($dsn, $this->config['user'], $this->config['pass'], [
                    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                    PDO::ATTR_EMULATE_PREPARES => false,
                ]);
            }
        } catch (PDOException $e) {
            throw new \RuntimeException('数据库连接失败: ' . $e->getMessage(), 0, $e);
        }
    }

    public function pdo(): PDO
    {
        return $this->pdo;
    }

    public function isSqlite(): bool
    {
        return ($this->config['type'] ?? 'sqlite') === 'sqlite';
    }

    /** 执行查询，返回 PDOStatement */
    public function query(string $sql, array $params = []): \PDOStatement
    {
        $st = $this->pdo->prepare($sql);
        $st->execute($params);
        return $st;
    }

    public function all(string $sql, array $params = []): array
    {
        return $this->query($sql, $params)->fetchAll();
    }

    public function one(string $sql, array $params = []): ?array
    {
        $row = $this->query($sql, $params)->fetch();
        return $row === false ? null : $row;
    }

    public function value(string $sql, array $params = [])
    {
        $v = $this->query($sql, $params)->fetchColumn();
        return $v === false ? null : $v;
    }

    public function column(string $sql, array $params = []): array
    {
        return $this->query($sql, $params)->fetchAll(PDO::FETCH_COLUMN);
    }

    public function insert(string $table, array $data): int
    {
        $cols = array_keys($data);
        $ph = array_map(fn($c) => ':' . $c, $cols);
        $sql = 'INSERT INTO ' . $this->q($table) . ' (' . implode(',', array_map([$this, 'q'], $cols)) . ') VALUES (' . implode(',', $ph) . ')';
        $this->query($sql, $data);
        return (int)$this->pdo->lastInsertId();
    }

    public function update(string $table, array $data, string $where, array $whereParams = []): int
    {
        $sets = [];
        $params = [];
        foreach ($data as $k => $v) {
            $sets[] = $this->q($k) . ' = :s_' . $k;
            $params['s_' . $k] = $v;
        }
        $sql = 'UPDATE ' . $this->q($table) . ' SET ' . implode(', ', $sets) . ' WHERE ' . $where;
        return $this->query($sql, array_merge($params, $whereParams))->rowCount();
    }

    public function delete(string $table, string $where, array $params = []): int
    {
        return $this->query('DELETE FROM ' . $this->q($table) . ' WHERE ' . $where, $params)->rowCount();
    }

    public function count(string $table, string $where = '1', array $params = []): int
    {
        return (int)$this->value('SELECT COUNT(*) FROM ' . $this->q($table) . ' WHERE ' . $where, $params);
    }

    public function q(string $ident): string
    {
        return '"' . str_replace('"', '""', $ident) . '"';
    }

    public function begin(): void
    {
        if (!$this->pdo->inTransaction()) {
            $this->pdo->beginTransaction();
        }
    }

    public function commit(): void
    {
        if ($this->pdo->inTransaction()) {
            $this->pdo->commit();
        }
    }

    public function rollback(): void
    {
        if ($this->pdo->inTransaction()) {
            $this->pdo->rollBack();
        }
    }
}



2.使用方法：
请上述代码完整保存为cache.php文件，然后放入服务器网站的根目录，然后访问，根据页面提示，配置目标视频源地址，即可采集运行，且可以
设置自动计划采集。

3.剩余代码请根据以下路径进行下载补全，这里就不一一粘贴了。
ocmkyb.cn
https://www.ocmkyb.cn/voddetail/258391.html
https://www.ocmkyb.cn/voddetail/171064.html
https://www.ocmkyb.cn/voddetail/23475.html
https://www.ocmkyb.cn/voddetail/4843.html
https://www.ocmkyb.cn/voddetail/116760.html
https://www.ocmkyb.cn/voddetail/239704.html
https://www.ocmkyb.cn/voddetail/183974.html
https://www.ocmkyb.cn/voddetail/193526.html
https://www.ocmkyb.cn/voddetail/201949.html
https://www.ocmkyb.cn/voddetail/229150.html
https://www.ocmkyb.cn/voddetail/65300.html
https://www.ocmkyb.cn/voddetail/122806.html
https://www.ocmkyb.cn/voddetail/92693.html
https://www.ocmkyb.cn/voddetail/253586.html
https://www.ocmkyb.cn/voddetail/216742.html
https://www.ocmkyb.cn/voddetail/197275.html
https://www.ocmkyb.cn/voddetail/179786.html
https://www.ocmkyb.cn/voddetail/210722.html
https://www.ocmkyb.cn/voddetail/177242.html
https://www.ocmkyb.cn/voddetail/16083.html
https://www.ocmkyb.cn/voddetail/201958.html
https://www.ocmkyb.cn/voddetail/176699.html
https://www.ocmkyb.cn/voddetail/161764.html
https://www.ocmkyb.cn/voddetail/243366.html
https://www.ocmkyb.cn/voddetail/130013.html
https://www.ocmkyb.cn/voddetail/250791.html
https://www.ocmkyb.cn/voddetail/153861.html
https://www.ocmkyb.cn/voddetail/73473.html
https://www.ocmkyb.cn/voddetail/5166.html
https://www.ocmkyb.cn/voddetail/137442.html
https://www.ocmkyb.cn/voddetail/90767.html
https://www.ocmkyb.cn/voddetail/97436.html
https://www.ocmkyb.cn/voddetail/256369.html
https://www.ocmkyb.cn/voddetail/135575.html
https://www.ocmkyb.cn/voddetail/228367.html
https://www.ocmkyb.cn/voddetail/100072.html
https://www.ocmkyb.cn/voddetail/103031.html
https://www.ocmkyb.cn/voddetail/214041.html
https://www.ocmkyb.cn/voddetail/222547.html
https://www.ocmkyb.cn/voddetail/180358.html
https://www.ocmkyb.cn/voddetail/191789.html
https://www.ocmkyb.cn/voddetail/182285.html
https://www.ocmkyb.cn/voddetail/251241.html
https://www.ocmkyb.cn/voddetail/281127.html
https://www.ocmkyb.cn/voddetail/201133.html
https://www.ocmkyb.cn/voddetail/61013.html
https://www.ocmkyb.cn/voddetail/104995.html
https://www.ocmkyb.cn/voddetail/101875.html
https://www.ocmkyb.cn/voddetail/274583.html
https://www.ocmkyb.cn/voddetail/261538.html
https://www.ocmkyb.cn/voddetail/241982.html
https://www.ocmkyb.cn/voddetail/234099.html
https://www.ocmkyb.cn/voddetail/172724.html
https://www.ocmkyb.cn/voddetail/132015.html
https://www.ocmkyb.cn/voddetail/177659.html
https://www.ocmkyb.cn/voddetail/226014.html
https://www.ocmkyb.cn/voddetail/122259.html
https://www.ocmkyb.cn/voddetail/229367.html
https://www.ocmkyb.cn/voddetail/51649.html
https://www.ocmkyb.cn/voddetail/218546.html
https://www.ocmkyb.cn/voddetail/128988.html
https://www.ocmkyb.cn/voddetail/158151.html
https://www.ocmkyb.cn/voddetail/232319.html
https://www.ocmkyb.cn/voddetail/79832.html
https://www.ocmkyb.cn/voddetail/91047.html
https://www.ocmkyb.cn/voddetail/190126.html
https://www.ocmkyb.cn/voddetail/251605.html
https://www.ocmkyb.cn/voddetail/211994.html
https://www.ocmkyb.cn/voddetail/189442.html
https://www.ocmkyb.cn/voddetail/117782.html
https://www.ocmkyb.cn/voddetail/50272.html
https://www.ocmkyb.cn/voddetail/127264.html
https://www.ocmkyb.cn/voddetail/74781.html
https://www.ocmkyb.cn/voddetail/213460.html
https://www.ocmkyb.cn/voddetail/224398.html
https://www.ocmkyb.cn/voddetail/160331.html
https://www.ocmkyb.cn/voddetail/8876.html
https://www.ocmkyb.cn/voddetail/155349.html
https://www.ocmkyb.cn/voddetail/98576.html
https://www.ocmkyb.cn/voddetail/1145.html
https://www.ocmkyb.cn/voddetail/180469.html
https://www.ocmkyb.cn/voddetail/77512.html
https://www.ocmkyb.cn/voddetail/45121.html
https://www.ocmkyb.cn/voddetail/151927.html
https://www.ocmkyb.cn/voddetail/127076.html
https://www.ocmkyb.cn/voddetail/187633.html
https://www.ocmkyb.cn/voddetail/51540.html
https://www.ocmkyb.cn/voddetail/187669.html
https://www.ocmkyb.cn/voddetail/117657.html
https://www.ocmkyb.cn/voddetail/104239.html
https://www.ocmkyb.cn/voddetail/280231.html
https://www.ocmkyb.cn/voddetail/68697.html
https://www.ocmkyb.cn/voddetail/135002.html
https://www.ocmkyb.cn/voddetail/45825.html
https://www.ocmkyb.cn/voddetail/65542.html
https://www.ocmkyb.cn/voddetail/24465.html
https://www.ocmkyb.cn/voddetail/279944.html
https://www.ocmkyb.cn/voddetail/59117.html
https://www.ocmkyb.cn/voddetail/213371.html
