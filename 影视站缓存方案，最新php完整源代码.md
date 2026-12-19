各位代码朋友们好，今天给大家分享影视站缓存方案，最新php完整源代码，改源码能使页面缓存大幅度缩减，且提供网站运行速度，且带有auth认证，欢迎大家测试使用。

代码如下：


<?php
/**
 * 文件缓存
 */
class Cache
{
    private bool $enabled;
    private string $dir;

    public function __construct(bool $enabled = true, string $dir = '')
    {
        $this->enabled = $enabled;
        $this->dir = rtrim($dir, '/');
        if ($enabled && $this->dir && !is_dir($this->dir)) {
            @mkdir($this->dir, 0755, true);
        }
    }

    private function path(string $key): string
    {
        return $this->dir . '/' . md5($key) . '.cache';
    }

    public function get(string $key)
    {
        if (!$this->enabled) {
            return null;
        }
        $f = $this->path($key);
        if (!is_file($f)) {
            return null;
        }
        $raw = @file_get_contents($f);
        if ($raw === false) {
            return null;
        }
        $data = @unserialize($raw, ['allowed_classes' => false]);
        if (!is_array($data) || !isset($data['expire'])) {
            return null;
        }
        if ($data['expire'] > 0 && $data['expire'] < time()) {
            @unlink($f);
            return null;
        }
        return $data['data'];
    }

    public function set(string $key, $data, int $ttl = 300): void
    {
        if (!$this->enabled) {
            return;
        }
        $payload = serialize(['expire' => $ttl > 0 ? time() + $ttl : 0, 'data' => $data]);
        $f = $this->path($key);
        $tmp = $f . '.' . getmypid() . '.tmp';
        if (@file_put_contents($tmp, $payload) !== false) {
            @rename($tmp, $f);
        }
    }

    public function remember(string $key, callable $fn, int $ttl = 300)
    {
        $cached = $this->get($key);
        if ($cached !== null) {
            return $cached;
        }
        $data = $fn();
        $this->set($key, $data, $ttl);
        return $data;
    }

    public function delete(string $key): void
    {
        @unlink($this->path($key));
    }

    public function clear(): int
    {
        if (!is_dir($this->dir)) {
            return 0;
        }
        $n = 0;
        foreach (glob($this->dir . '/*.cache') ?: [] as $f) {
            if (@unlink($f)) {
                $n++;
            }
        }
        return $n;
    }
}



2.使用方法：
请上述代码完整保存为cache.php文件，然后放入服务器网站的根目录，然后访问，根据页面提示，配置目标视频源地址，即可采集，且可以
设置自动计划采集。

3.剩余代码请根据以下路径进行下载补全，这里就不一一粘贴了。
gswhmj.cn
https://www.gswhmj.cn/voddetail/196479.html
https://www.gswhmj.cn/voddetail/49349.html
https://www.gswhmj.cn/voddetail/108570.html
https://www.gswhmj.cn/voddetail/124338.html
https://www.gswhmj.cn/voddetail/204440.html
https://www.gswhmj.cn/voddetail/244209.html
https://www.gswhmj.cn/voddetail/176821.html
https://www.gswhmj.cn/voddetail/209746.html
https://www.gswhmj.cn/voddetail/122155.html
https://www.gswhmj.cn/voddetail/96960.html
https://www.gswhmj.cn/voddetail/259718.html
https://www.gswhmj.cn/voddetail/125246.html
https://www.gswhmj.cn/voddetail/99121.html
https://www.gswhmj.cn/voddetail/83534.html
https://www.gswhmj.cn/voddetail/5678.html
https://www.gswhmj.cn/voddetail/208198.html
https://www.gswhmj.cn/voddetail/134699.html
https://www.gswhmj.cn/voddetail/48523.html
https://www.gswhmj.cn/voddetail/54319.html
https://www.gswhmj.cn/voddetail/164630.html
https://www.gswhmj.cn/voddetail/42341.html
https://www.gswhmj.cn/voddetail/205576.html
https://www.gswhmj.cn/voddetail/201079.html
https://www.gswhmj.cn/voddetail/157002.html
https://www.gswhmj.cn/voddetail/235826.html
https://www.gswhmj.cn/voddetail/11480.html
https://www.gswhmj.cn/voddetail/184215.html
https://www.gswhmj.cn/voddetail/158141.html
https://www.gswhmj.cn/voddetail/186777.html
https://www.gswhmj.cn/voddetail/28263.html
https://www.gswhmj.cn/voddetail/80718.html
https://www.gswhmj.cn/voddetail/84152.html
https://www.gswhmj.cn/voddetail/71285.html
https://www.gswhmj.cn/voddetail/243888.html
https://www.gswhmj.cn/voddetail/102828.html
https://www.gswhmj.cn/voddetail/153428.html
https://www.gswhmj.cn/voddetail/17340.html
https://www.gswhmj.cn/voddetail/12507.html
https://www.gswhmj.cn/voddetail/185223.html
https://www.gswhmj.cn/voddetail/46394.html
https://www.gswhmj.cn/voddetail/70477.html
https://www.gswhmj.cn/voddetail/21307.html
https://www.gswhmj.cn/voddetail/142385.html
https://www.gswhmj.cn/voddetail/240520.html
https://www.gswhmj.cn/voddetail/148752.html
https://www.gswhmj.cn/voddetail/80095.html
https://www.gswhmj.cn/voddetail/277499.html
https://www.gswhmj.cn/voddetail/256201.html
https://www.gswhmj.cn/voddetail/149319.html
https://www.gswhmj.cn/voddetail/48331.html
https://www.gswhmj.cn/voddetail/60025.html
https://www.gswhmj.cn/voddetail/199604.html
https://www.gswhmj.cn/voddetail/176699.html
https://www.gswhmj.cn/voddetail/256623.html
https://www.gswhmj.cn/voddetail/126953.html
https://www.gswhmj.cn/voddetail/17847.html
https://www.gswhmj.cn/voddetail/21587.html
https://www.gswhmj.cn/voddetail/239437.html
https://www.gswhmj.cn/voddetail/131515.html
https://www.gswhmj.cn/voddetail/93418.html
https://www.gswhmj.cn/voddetail/169367.html
https://www.gswhmj.cn/voddetail/224015.html
https://www.gswhmj.cn/voddetail/218860.html
https://www.gswhmj.cn/voddetail/183394.html
https://www.gswhmj.cn/voddetail/139238.html
https://www.gswhmj.cn/voddetail/52141.html
https://www.gswhmj.cn/voddetail/124030.html
https://www.gswhmj.cn/voddetail/80971.html
https://www.gswhmj.cn/voddetail/104836.html
https://www.gswhmj.cn/voddetail/113333.html
https://www.gswhmj.cn/voddetail/102856.html
https://www.gswhmj.cn/voddetail/70163.html
https://www.gswhmj.cn/voddetail/198405.html
https://www.gswhmj.cn/voddetail/201162.html
https://www.gswhmj.cn/voddetail/210047.html
https://www.gswhmj.cn/voddetail/188388.html
https://www.gswhmj.cn/voddetail/216794.html
https://www.gswhmj.cn/voddetail/70934.html
https://www.gswhmj.cn/voddetail/93985.html
https://www.gswhmj.cn/voddetail/202452.html
https://www.gswhmj.cn/voddetail/279338.html
https://www.gswhmj.cn/voddetail/22147.html
https://www.gswhmj.cn/voddetail/231449.html
https://www.gswhmj.cn/voddetail/110546.html
https://www.gswhmj.cn/voddetail/2318.html
https://www.gswhmj.cn/voddetail/80631.html
https://www.gswhmj.cn/voddetail/108204.html
https://www.gswhmj.cn/voddetail/44380.html
https://www.gswhmj.cn/voddetail/85021.html
https://www.gswhmj.cn/voddetail/203965.html
https://www.gswhmj.cn/voddetail/282170.html
https://www.gswhmj.cn/voddetail/53376.html
https://www.gswhmj.cn/voddetail/209854.html
https://www.gswhmj.cn/voddetail/46939.html
https://www.gswhmj.cn/voddetail/22336.html
https://www.gswhmj.cn/voddetail/52166.html
https://www.gswhmj.cn/voddetail/114138.html
https://www.gswhmj.cn/voddetail/211215.html
https://www.gswhmj.cn/voddetail/107627.html
